<script lang="ts">
  import { tick } from 'svelte';
  import { app, now } from '../state.svelte';
  import {
    addItem,
    availablePoints,
    cancelTab,
    checkIn,
    creditTab,
    freeProduct,
    inBar,
    incrementLine,
    payAmount,
    payPart,
    recentFreeItems,
    redeemReward,
    removeItem,
    setDiscountSteps,
    settleTogether,
    tabSince,
    tabSummary,
    type Deposit,
    type Product,
    type Tab,
    type TabLine,
  } from '../lib/db';
  import { searchMenu } from '../lib/menu';
  import { formatEuro, parseEuro, pointsFor, tabTotal } from '../lib/money';
  import { formatDay, formatTime } from './format';
  import Icon from './Icon.svelte';
  import { categoryIcon, icons } from './icons';

  let { tab }: { tab: Tab } = $props();

  let products = $derived(app.db.products.filter((p) => !p.hidden));
  let categories = $derived([...new Set(products.map((p) => p.category))]);
  let picked = $state('');
  // Falls back to the first category when the picked one has no visible drinks (left).
  let category = $derived(categories.includes(picked) ? picked : categories[0]);

  // "＋ Frei": a drink not on the menu yet, typed in and booked straight onto the tab.
  const FREE = '＋ Frei';
  let free = $derived(picked === FREE);
  let freeName = $state('');
  let freePrice = $state('');
  let freeCategory = $state('Sonstiges');
  let freeError = $state('');
  let freeCategories = $derived([...new Set([...categories, 'Sonstiges'])]);
  let recent = $derived(recentFreeItems(app.db));

  function bookFree(e: SubmitEvent) {
    e.preventDefault();
    try {
      addItem(tab, freeProduct(freeName, freeCategory, parseEuro(freePrice) ?? 0));
      freeError = '';
    } catch (err) {
      freeError = (err as Error).message;
    }
  }

  // Search across all categories; while something is typed, its hits replace the category's tiles.
  let search = $state('');
  let query = $derived(search.trim());
  let hits = $derived(query ? searchMenu([...products, ...recent], query) : []);
  let searchInput = $state<HTMLInputElement>();
  let freePriceInput = $state<HTMLInputElement>();

  function pickCategory(c: string) {
    picked = c;
    search = '';
  }

  function book(p: Product) {
    addItem(tab, p);
    if (!query) return;
    search = '';
    searchInput?.blur(); // closes the iPad keyboard, which stays open when a button is tapped
  }

  async function freeFromSearch() {
    freeName = query;
    freePrice = freeError = '';
    pickCategory(FREE);
    await tick();
    freePriceInput?.focus();
  }

  let summary = $derived(tabSummary(app.db, tab));
  let count = $derived(tab.lines.reduce((sum, l) => sum + l.qty, 0));

  // Evenings on a tab that was credited: one separator per evening, only when there is more than one.
  const visitOf = (l: TabLine) => l.visit ?? tab.openedAt;
  let evenings = $derived(new Set(tab.lines.map(visitOf)).size);
  const eveningCents = (visit: string) =>
    tab.lines.reduce((sum, l) => sum + (visitOf(l) === visit ? l.priceCents * l.qty : 0), 0);
  // ponytail: separators assume lines of one evening are contiguous, true because new lines are appended
  const eveningStarts = (i: number) => i === 0 || visitOf(tab.lines[i - 1]) !== visitOf(tab.lines[i]);
  const eveningLabel = (l: TabLine) => (!l.visit && !tab.creditedAt ? 'Heute' : formatDay(visitOf(l)));
  const eveningEnds = (i: number) => i === tab.lines.length - 1 || visitOf(tab.lines[i + 1]) !== visitOf(tab.lines[i]);
  // A deposit sits under the last evening that began before it was paid.
  const depositEvening = (d: Deposit) => {
    const visits = tab.lines.map(visitOf).sort();
    return visits.filter((v) => v <= d.at).at(-1) ?? visits[0];
  };
  const depositsAfter = (i: number) =>
    eveningEnds(i) ? (tab.deposits ?? []).filter((d) => depositEvening(d) === visitOf(tab.lines[i])) : [];

  let redeemDialog: HTMLDialogElement;
  let settleDialog: HTMLDialogElement;
  let partDialog: HTMLDialogElement;
  let amountDialog: HTMLDialogElement;
  let renameDialog: HTMLDialogElement;
  let error = $state('');

  // Paying together: other open tabs this guest also pays, and whose tab pays (gets all points).
  let others = $derived(inBar(app.db).filter((t) => t.id !== tab.id));
  let together = $state<string[]>([]);
  let payerId = $state('');
  let group = $derived([tab, ...others.filter((t) => together.includes(t.id))]);
  let payer = $derived(group.find((t) => t.id === payerId) ?? tab);
  let groupPaid = $derived(group.reduce((sum, t) => sum + tabSummary(app.db, t).paidCents, 0));
  // "Aufs Haus": the owner's own discount on the group's sum, typed in euro.
  let houseText = $state('');
  let houseReason = $state('');
  let houseCents = $derived(houseText.trim() ? parseEuro(houseText) : 0);
  let houseError = $derived(
    houseCents === null ? 'Bitte einen Betrag wie 3,50 eintippen' : houseCents > groupPaid ? `Höchstens ${formatEuro(groupPaid)}` : '',
  );
  let cashCents = $derived(groupPaid - (houseError ? 0 : (houseCents ?? 0)));
  let groupPoints = $derived(payer.customerId ? pointsFor(cashCents, app.db.settings.pointsPerEuro) : 0);

  // Paying part: how many of each line are paid now.
  let partQtys = $state<number[]>([]);
  let partCents = $derived(tabTotal(tab.lines.map((l, i) => ({ priceCents: l.priceCents, qty: partQtys[i] ?? 0 }))));

  // "Betrag zahlen": a free amount below what is due, the rest stays on the tab.
  let amountText = $state('');
  let amountCents = $derived(amountText.trim() ? parseEuro(amountText) : 0);
  let amountError = $derived(
    amountCents === null
      ? 'Bitte einen Betrag wie 50 eintippen'
      : amountCents > summary.paidCents
        ? `Höchstens ${formatEuro(summary.paidCents)} offen`
        : amountCents === summary.paidCents
          ? 'Das ist alles, bitte Abrechnen tippen'
          : '',
  );

  let newLabel = $state('');

  function tryRedeem(action: () => void) {
    try {
      action();
      error = '';
    } catch (e) {
      error = (e as Error).message;
    }
  }

  function showSettle() {
    together = [];
    payerId = tab.id;
    houseText = '';
    houseReason = '';
    settleDialog.showModal();
  }

  function doSettle() {
    settleTogether(app.db, group.map((t) => t.id), payer.id, now(), { cents: houseCents ?? 0, reason: houseReason });
    settleDialog.close();
    app.selectedTabId = null;
  }

  function showPart() {
    partQtys = tab.lines.map(() => 0);
    partDialog.showModal();
  }

  function doPayPart() {
    try {
      payPart(app.db, tab.id, partQtys, now());
    } catch (e) {
      error = (e as Error).message;
      return;
    }
    partDialog.close();
    if (!app.db.tabs.includes(tab)) app.selectedTabId = null;
  }

  function showAmount() {
    amountText = '';
    amountDialog.showModal();
  }

  function doPayAmount(then: 'credit' | 'open') {
    payAmount(app.db, tab.id, amountCents ?? 0, now(), then);
    amountDialog.close();
    if (then === 'credit') app.selectedTabId = null;
  }

  function showRename() {
    newLabel = tab.label;
    renameDialog.showModal();
  }

  function doRename(e: SubmitEvent) {
    e.preventDefault();
    if (newLabel.trim()) tab.label = newLabel.trim();
    renameDialog.close();
  }

  function doCredit() {
    if (!confirm(`${tab.label} anschreiben? ${formatEuro(summary.paidCents)} bleiben offen.`)) return;
    creditTab(app.db, tab.id, now());
    app.selectedTabId = null;
  }

  function doCancel() {
    const question =
      (tab.creditedAt
        ? `„${tab.label}“ löschen? ${formatEuro(summary.paidCents)} angeschrieben gehen verloren.`
        : `Deckel „${tab.label}“ ohne Abrechnen löschen?`) +
      (summary.prepaidCents ? ` Die angezahlten ${formatEuro(summary.prepaidCents)} bleiben in der Kasse.` : '');
    if ((tab.lines.length || tab.creditedAt) && !confirm(question)) return;
    cancelTab(app.db, tab.id);
    app.selectedTabId = null;
  }
</script>

<div class="panel-grid">
  <div class="menu">
    <header class="row">
      <h2>{tab.label}</h2>
      <button class="small icon-only" aria-label="Deckel umbenennen" onclick={showRename}><Icon svg={icons.pen} size={18} /></button>
      <span class="grow"></span>
      {#if tab.creditedAt}
        <span class="badge">angeschrieben seit {formatDay(tabSince(tab))}</span>
      {:else}
        <span class="muted">seit {formatTime(tab.openedAt)}</span>
      {/if}
    </header>

    {#if tab.creditedAt}
      <div class="away">
        <p>{tab.label} ist gerade nicht da. Abrechnen geht auch so; für neue Getränke erst „Ist wieder da“ tippen (oder die Karte scannen).</p>
        <button class="primary" onclick={() => checkIn(app.db, tab.customerId!, now())}>Ist wieder da</button>
      </div>
    {:else}

    <div class="search">
      <input
        placeholder="Getränk suchen"
        aria-label="Getränk suchen"
        autocomplete="off"
        autocorrect="off"
        autocapitalize="off"
        spellcheck="false"
        enterkeyhint="search"
        bind:value={search}
        bind:this={searchInput}
        onkeydown={(e) => e.key === 'Enter' && searchInput?.blur()}
      />
      {#if search}
        <button
          aria-label="Suche leeren"
          onclick={() => {
            search = '';
            searchInput?.focus();
          }}>✕</button
        >
      {/if}
    </div>

    <div class="cats">
      <!-- first, so it never hides behind the scrolling category row -->
      <button class="chip" class:active={free && !query} onclick={() => pickCategory(FREE)}>{FREE}</button>
      {#each categories as c (c)}
        <button class="chip" class:active={!free && !query && c === category} onclick={() => pickCategory(c)}
          ><Icon svg={categoryIcon(c)} size={18} />{c}</button
        >
      {/each}
    </div>

    {#snippet tile(p: Product)}
      <button class="tile" onclick={() => book(p)}>
        <span class="tile-icon"><Icon svg={categoryIcon(p.category)} /></span>
        {#if query}<span class="muted tile-category">{p.category}</span>{/if}
        <span class="tile-name">{p.name.replaceAll('/', '/​')}</span>
        <span class="tile-foot">
          <span><span class="muted">{p.size ? `${p.size} · ` : ''}</span><b class="num">{formatEuro(p.priceCents)}</b></span>
          <span class="plus" aria-hidden="true">+</span>
        </span>
      </button>
    {/snippet}

    {#if query}
      {#if hits.length}
        <div class="tiles">
          {#each hits as p (`${p.id}\u0000${p.priceCents}`)}{@render tile(p)}{/each}
        </div>
      {:else}
        <div class="no-hit">
          <p class="muted">„{query}“ steht nicht auf der Karte.</p>
          <button class="primary" onclick={freeFromSearch}>„{query}“ frei eintragen</button>
        </div>
      {/if}
    {:else if free}
      <div class="free-col">
        <form class="free" onsubmit={bookFree}>
          <input placeholder="Name, z. B. Kilkenny 0,4 l" aria-label="Name" bind:value={freeName} />
          <label class="row">
            <span class="grow">Preis</span>
            <input class="house-cents num" inputmode="decimal" placeholder="0,00" aria-label="Preis" bind:value={freePrice} bind:this={freePriceInput} />
            <span>€</span>
          </label>
          <label class="row">
            <span class="grow">Kategorie</span>
            <select bind:value={freeCategory}>
              {#each freeCategories as c (c)}<option>{c}</option>{/each}
            </select>
          </label>
          {#if freeError}<p class="error">{freeError}</p>{/if}
          <button type="submit" class="primary">Auf den Deckel</button>
        </form>
        {#if recent.length}
          <p class="muted heading">Zuletzt frei eingetragen</p>
          <div class="tiles">
            {#each recent as p (`${p.id}\u0000${p.priceCents}`)}{@render tile(p)}{/each}
          </div>
        {/if}
      </div>
    {:else}
      <div class="tiles">
        {#each products.filter((p) => p.category === category) as p (p.id)}{@render tile(p)}{/each}
      </div>
    {/if}
    {/if}
  </div>

  <aside class="deckel">
    <div>
      <h3>Deckel</h3>
      <span class="muted">{count} {count === 1 ? 'Getränk' : 'Getränke'}{tab.customerId ? '' : ' · ohne Karte'}</span>
    </div>
    <div class="scroll">
      {#each tab.lines as line, i (i)}
        {#if evenings > 1 && eveningStarts(i)}
          <div class="evening"><span class="grow">{eveningLabel(line)}</span><span class="num">{formatEuro(eveningCents(visitOf(line)))}</span></div>
        {/if}
        <div class="line">
          <span class="stepper">
            <button
              class="small"
              aria-label="Eins entfernen"
              disabled={summary.totalCents - line.priceCents < summary.prepaidCents}
              onclick={() => removeItem(tab, i)}>−</button
            >
            <b>{line.qty}</b>
            <button class="small" aria-label="Eins mehr" onclick={() => incrementLine(tab, i)}>+</button>
          </span>
          <span class="grow">{line.name.replaceAll('/', '/​')} <span class="muted">{line.size ?? ''}</span></span>
          <span class="num">{formatEuro(line.priceCents * line.qty)}</span>
        </div>
        {#each depositsAfter(i) as d}
          <div class="line gold">
            <span class="grow">Angezahlt {formatDay(d.at)}</span>
            <span class="num">−{formatEuro(d.cents)}</span>
          </div>
        {/each}
      {:else}
        <p class="muted empty">Getränk antippen, dann steht es hier.</p>
      {/each}
      {#each tab.rewards as r, i (i)}
        <div class="line">
          <span class="gold"><Icon svg={icons.gift} size={18} /></span>
          <span class="grow">{r.name}</span>
          <span class="muted">−{r.points} P.</span>
          <button class="small" aria-label="Prämie zurücknehmen" onclick={() => tab.rewards.splice(i, 1)}>−</button>
        </div>
      {/each}
      {#if summary.discountCents}
        <div class="line">
          <span class="grow">Rabatt ({tab.discountSteps * app.db.settings.discountPoints} P.)</span>
          <span class="num">−{formatEuro(summary.discountCents)}</span>
        </div>
      {/if}
      {#if tab.customerId}
        <button class="points" onclick={() => redeemDialog.showModal()}>
          <span class="gold">★ {availablePoints(app.db, tab)} Punkte frei</span>
          <span class="gold">Einlösen</span>
        </button>
      {/if}
    </div>
    <div class="foot">
      <div class="row total">
        <span class="grow">Summe</span>
        <span class="num">{formatEuro(summary.paidCents)}</span>
      </div>
      {#if tab.customerId}
        <span class="muted">+{summary.pointsEarned} Punkte beim Abrechnen</span>
      {/if}
      <button class="ok pay" onclick={showSettle}>Abrechnen</button>
      {#if tab.customerId}
        <div class="row">
          <button class="grow" onclick={showAmount} disabled={summary.paidCents < 2}>Betrag zahlen</button>
          {#if !tab.creditedAt}
            <button class="grow" onclick={doCredit} disabled={!tab.lines.length && !tab.rewards.length}>Anschreiben</button>
          {/if}
        </div>
      {/if}
      <div class="row">
        <button class="grow" onclick={showPart} disabled={!tab.lines.length}>Teil zahlen</button>
        <button class="danger grow" onclick={doCancel}>Löschen</button>
      </div>
    </div>
  </aside>
</div>

<dialog bind:this={redeemDialog} onclose={() => (error = '')}>
  <h2>Punkte einlösen</h2>
  <p>Frei: <b>{availablePoints(app.db, tab)} Punkte</b></p>
  <h3>Prämien</h3>
  <p class="muted">Prämien gibt es gratis, also nicht zusätzlich als Getränk buchen.</p>
  {#each app.db.rewards as r (r.id)}
    <div class="row line">
      <span class="grow">{r.name}</span>
      <span class="muted">{r.points} P.</span>
      <button
        class="small primary"
        disabled={availablePoints(app.db, tab) < r.points}
        onclick={() => tryRedeem(() => redeemReward(app.db, tab, r))}>Einlösen</button
      >
    </div>
  {:else}
    <p class="muted">Keine Prämien angelegt (Einstellungen).</p>
  {/each}
  <h3>Rabatt in €</h3>
  <p class="muted">
    {app.db.settings.discountPoints} Punkte = {formatEuro(app.db.settings.discountCents)} Rabatt
  </p>
  <div class="row">
    <button onclick={() => tryRedeem(() => setDiscountSteps(app.db, tab, tab.discountSteps - 1))} disabled={!tab.discountSteps}
      >−</button
    >
    <span class="grow center">{tab.discountSteps}× = {formatEuro(tab.discountSteps * app.db.settings.discountCents)}</span>
    <button onclick={() => tryRedeem(() => setDiscountSteps(app.db, tab, tab.discountSteps + 1))}>+</button>
  </div>
  {#if error}<p class="error">{error}</p>{/if}
  <button class="primary full" onclick={() => redeemDialog.close()}>Fertig</button>
</dialog>

<dialog bind:this={settleDialog}>
  <h2>Abrechnen: {tab.label}</h2>
  {#if others.length}
    <p class="muted">Zahlt auch für:</p>
    {#each others as t (t.id)}
      <label class="check">
        <input type="checkbox" value={t.id} bind:group={together} />
        <span class="grow">{t.label}</span>
        <span class="num">{formatEuro(tabSummary(app.db, t).paidCents)}</span>
      </label>
    {/each}
  {/if}
  {#if group.length > 1}
    <p class="muted">Wer zahlt?</p>
    <div class="row wrap">
      {#each group as t (t.id)}
        <button class="small" class:primary={t.id === payer.id} onclick={() => (payerId = t.id)}>{t.label}</button>
      {/each}
    </div>
    <div class="sums">
      {#each group as t (t.id)}
        <div class="row"><span class="grow">{t.label}</span><span class="num">{formatEuro(tabSummary(app.db, t).paidCents)}</span></div>
      {/each}
    </div>
  {:else}
    <div class="row"><span class="grow">Summe</span><span class="num">{formatEuro(summary.totalCents)}</span></div>
    {#if summary.discountCents}
      <div class="row"><span class="grow">Rabatt</span><span class="num">−{formatEuro(summary.discountCents)}</span></div>
    {/if}
    {#if summary.prepaidCents}
      <div class="row"><span class="grow">Angezahlt</span><span class="num">−{formatEuro(summary.prepaidCents)}</span></div>
    {/if}
  {/if}
  <div class="house">
    <label class="row">
      <span class="grow gold">Aufs Haus</span>
      <input class="house-cents num" inputmode="decimal" placeholder="0,00" bind:value={houseText} />
      <span>€</span>
    </label>
    <button class="small" onclick={() => (houseText = (groupPaid / 100).toFixed(2).replace('.', ','))}>Alles aufs Haus</button>
    <input placeholder="Grund (freiwillig), z. B. Geburtstag" aria-label="Grund" bind:value={houseReason} />
    {#if houseError}<p class="error">{houseError}</p>{/if}
  </div>
  <div class="row kassieren"><b class="grow">Kassieren</b><b class="num">{formatEuro(cashCents)}</b></div>
  <p class="muted">Zählt in die laufende Schicht.</p>
  {#each group as t (t.id)}
    {#each t.rewards as r, i (i)}
      <p>Gratis ausgeben: {r.name}{#if group.length > 1} ({t.label}){/if}</p>
    {/each}
  {/each}
  {#if group.length > 1}
    <p>
      {#if payer.customerId}★ {payer.label} bekommt +{groupPoints} Punkte (für alle {group.length} Deckel){:else}Keine Punkte:
        {payer.label} zahlt ohne Karte.{/if}
    </p>
  {:else if tab.customerId}
    <p>
      +{groupPoints} Punkte{#if summary.pointsSpent}, −{summary.pointsSpent} eingelöst{/if}
    </p>
  {/if}
  <div class="row">
    <button class="grow" onclick={() => settleDialog.close()}>Zurück</button>
    <button class="ok grow" disabled={!!houseError} onclick={doSettle}>Bezahlt</button>
  </div>
</dialog>

<dialog bind:this={partDialog} onclose={() => (error = '')}>
  <h2>Teil zahlen: {tab.label}</h2>
  <p class="muted">Antippen, was jetzt bezahlt wird:</p>
  {#each tab.lines as line, i (i)}
    <div class="row line">
      <span class="grow">{line.name} {line.size ?? ''} <span class="muted">(von {line.qty})</span></span>
      <button class="small" aria-label="Eins weniger" disabled={!partQtys[i]} onclick={() => partQtys[i]--}>−</button>
      <span class="qty">{partQtys[i]}</span>
      <button class="small" aria-label="Eins mehr" disabled={partQtys[i] >= line.qty} onclick={() => partQtys[i]++}>+</button>
      <span class="num part">{partQtys[i] ? formatEuro(line.priceCents * partQtys[i]) : '–'}</span>
    </div>
  {/each}
  <div class="row kassieren"><b class="grow">Kassieren</b><b class="num">{formatEuro(partCents)}</b></div>
  <div class="row muted"><span class="grow">Bleibt offen</span><span class="num">{formatEuro(summary.totalCents - summary.prepaidCents - partCents)}</span></div>
  <p class="muted">Teilzahlung ohne Punkte. Zählt in die laufende Schicht.</p>
  {#if error}<p class="error">{error}</p>{/if}
  <div class="row">
    <button class="grow" onclick={() => partDialog.close()}>Zurück</button>
    <button class="ok grow" disabled={!partCents} onclick={doPayPart}>Teil bezahlt</button>
  </div>
</dialog>

<dialog bind:this={amountDialog}>
  <h2>Betrag zahlen: {tab.label}</h2>
  <div class="row"><span class="grow">Offen</span><span class="num">{formatEuro(summary.paidCents)}</span></div>
  <label class="row amount">
    <span class="grow gold">Er zahlt</span>
    <input class="house-cents num" inputmode="decimal" placeholder="0,00" bind:value={amountText} />
    <span>€</span>
  </label>
  {#if amountError}<p class="error">{amountError}</p>{/if}
  <div class="row kassieren"><b class="grow">Kassieren</b><b class="num">{formatEuro(amountError ? 0 : (amountCents ?? 0))}</b></div>
  {#if !amountError && amountCents}
    <div class="row"><span class="grow">Rest bleibt</span><span class="num">{formatEuro(summary.paidCents - amountCents)}</span></div>
    <p>★ +{pointsFor(amountCents, app.db.settings.pointsPerEuro)} Punkte</p>
  {/if}
  <p class="muted">Zählt in die laufende Schicht.</p>
  <div class="actions">
    <button class="ok" disabled={!!amountError || !amountCents} onclick={() => doPayAmount('credit')}
      >{tab.creditedAt ? 'Bezahlt, bleibt angeschrieben' : 'Bezahlt, Rest anschreiben'}</button
    >
    <button disabled={!!amountError || !amountCents} onclick={() => doPayAmount('open')}
      >{tab.creditedAt ? 'Bezahlt, ist wieder da' : 'Bezahlt, bleibt offen'}</button
    >
    <button onclick={() => amountDialog.close()}>Zurück</button>
  </div>
</dialog>

<dialog bind:this={renameDialog}>
  <form onsubmit={doRename}>
    <h2>Deckel umbenennen</h2>
    <label>Name oder Tisch <input bind:value={newLabel} /></label>
    <div class="row">
      <button type="button" class="grow" onclick={() => renameDialog.close()}>Abbrechen</button>
      <button type="submit" class="primary grow" disabled={!newLabel.trim()}>Speichern</button>
    </div>
  </form>
</dialog>

<style>
  .panel-grid {
    height: 100%;
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(280px, 320px);
  }
  .away {
    display: grid;
    gap: 0.8rem;
    justify-items: start;
    margin-top: 2rem;
    max-width: 32rem;
  }
  .away p {
    margin: 0;
  }
  .evening {
    display: flex;
    gap: 0.5rem;
    padding: 0.5rem 0 0.2rem;
    border-top: 1px dashed var(--line);
    color: var(--accent-ink);
    font-size: 0.85rem;
    font-weight: 600;
  }
  .menu {
    min-height: 0;
    padding: 1rem 1.2rem;
    display: grid;
    grid-template-rows: auto auto auto minmax(0, 1fr);
    gap: 0.9rem;
  }
  .search {
    position: relative;
  }
  .search input {
    padding-right: 3.2rem;
  }
  .search button {
    position: absolute;
    inset: 0 0 0 auto;
    width: 48px;
    min-height: 0;
    padding: 0;
    background: none;
    border-color: transparent;
    color: var(--muted);
  }
  .no-hit {
    display: grid;
    gap: 0.6rem;
    align-content: start;
    justify-items: start;
    overflow-wrap: anywhere;
  }
  .no-hit p {
    margin: 0;
  }
  h2 {
    margin: 0;
    font-size: 1.6rem;
  }
  h3 {
    margin: 0;
    font-size: 1.15rem;
  }
  .icon-only {
    min-width: 40px;
    display: grid;
    place-items: center;
    color: var(--muted);
    background: none;
    border-color: transparent;
  }
  .cats {
    display: flex;
    gap: 0.45rem;
    overflow-x: auto;
    scrollbar-width: none;
    padding-bottom: 2px;
  }
  .tiles {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
    grid-auto-rows: min-content;
    gap: 0.7rem;
    overflow-y: auto;
    padding: 2px 2px 1rem;
  }
  .free-col {
    min-height: 0;
    overflow-y: auto;
  }
  .free-col .tiles {
    overflow: visible;
  }
  .free {
    display: grid;
    gap: 0.6rem;
    max-width: 32rem;
    padding: 2px;
  }
  .free-col .heading {
    margin: 1.2rem 0 0.5rem;
    font-size: 0.85rem;
  }
  .tile {
    display: grid;
    gap: 0.45rem;
    padding: 0.75rem;
    text-align: left;
    border: 1px solid var(--card-border);
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    font-weight: 500;
    overflow-wrap: anywhere;
  }
  .tile-icon {
    width: 36px;
    height: 36px;
    border-radius: 10px;
    background: var(--panel-2);
    color: var(--accent-ink);
    display: grid;
    place-items: center;
  }
  .tile-category {
    font-size: 0.82rem;
  }
  .tile-name {
    font-weight: 600;
    line-height: 1.25;
  }
  .tile-foot {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.4rem;
    font-size: 0.9rem;
  }
  .plus {
    width: 30px;
    height: 30px;
    flex: none;
    border-radius: 50%;
    background: var(--accent);
    color: var(--accent-text);
    display: grid;
    place-items: center;
    font-size: 1.2rem;
    font-weight: 700;
  }
  .deckel {
    min-height: 0;
    background: var(--panel);
    border-left: 1px solid var(--line);
    padding: 1rem;
    display: grid;
    grid-template-rows: auto minmax(0, 1fr) auto;
    gap: 0.8rem;
  }
  .scroll {
    overflow-y: auto;
  }
  .line {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    padding: 0.45rem 0;
    border-bottom: 1px solid var(--line);
  }
  .line .grow {
    min-width: 0;
    overflow-wrap: break-word; /* long names wrap at the "/" (zero-width space) */
  }
  .stepper {
    display: inline-flex;
    align-items: center;
    gap: 0.15rem;
    background: var(--panel-2);
    border-radius: 99px;
    padding: 2px;
  }
  .stepper button {
    min-width: 32px;
    min-height: 32px;
    padding: 0;
    border-radius: 50%;
    background: none;
    border-color: transparent;
  }
  .stepper b {
    min-width: 1.5ch;
    text-align: center;
  }
  .empty {
    margin-top: 2rem;
    text-align: center;
  }
  .points {
    width: 100%;
    margin-top: 0.8rem;
    display: flex;
    justify-content: space-between;
    background: var(--panel-2);
    border-color: transparent;
  }
  .foot {
    display: grid;
    gap: 0.5rem;
  }
  .total {
    font-size: 1.35rem;
    font-weight: 600;
  }
  .pay {
    min-height: 56px;
    font-size: 1.1rem;
  }
  @media (max-width: 900px) {
    .panel-grid {
      grid-template-columns: 1fr;
      grid-template-rows: minmax(0, 1fr) auto;
    }
    .deckel {
      border-left: none;
      border-top: 1px solid var(--line);
      max-height: 45dvh;
    }
  }
  .center {
    text-align: center;
  }
  .error {
    color: var(--danger);
  }
  .full {
    width: 100%;
    margin-top: 1rem;
  }
  .wrap {
    flex-wrap: wrap;
  }
  .sums {
    border-top: 1px solid var(--line);
    margin-top: 0.6rem;
    padding-top: 0.4rem;
  }
  .qty {
    min-width: 2ch;
    text-align: center;
  }
  .part {
    min-width: 5rem;
    text-align: right;
  }
  .house {
    display: grid;
    gap: 0.5rem;
    margin-top: 0.8rem;
    padding: 0.75rem;
    border-radius: var(--radius);
    background: var(--panel-2);
  }
  .house-cents {
    width: 7rem;
    text-align: right;
  }
  .amount {
    margin-top: 0.8rem;
    padding: 0.75rem;
    border-radius: var(--radius);
    background: var(--panel-2);
  }
  .actions {
    display: grid;
    gap: 0.5rem;
  }
  .kassieren {
    font-size: 1.45rem;
    font-weight: 600;
    margin: 0.8rem 0 0.4rem;
  }
</style>
