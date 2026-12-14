<script>
    import { onMount } from 'svelte';

    const categories = [
        { id: 'produce', label: 'Produce', icon: '🥬' },
        { id: 'bakery', label: 'Bakery', icon: '🥖' },
        { id: 'dairy', label: 'Dairy', icon: '🥛' },
        { id: 'pantry', label: 'Pantry', icon: '🫙' },
        { id: 'other', label: 'Other', icon: '🛒' }
    ];

    let newItem = $state('');
    let items = $state([]);
    let itemsLoaded = $state(false);
    let selectedCategory = $state('produce');
    let selectedAisle = $state('produce');
    let selectedFilter = $state('all');
    let searchQuery = $state('');
    let remainingCount = $derived(items.filter((item) => !item.done).length);
    let completedCount = $derived(items.length - remainingCount);
    let progress = $derived(items.length ? Math.round((completedCount / items.length) * 100) : 0);
    let visibleItems = $derived(items.filter((item) => {
        const matchesFilter = selectedFilter === 'all'
            || (selectedFilter === 'to-get' && !item.done)
            || (selectedFilter === 'picked-up' && item.done)
            || (selectedFilter === 'category' && item.category === selectedAisle);
        const matchesSearch = item.name.toLowerCase().includes(searchQuery.trim().toLowerCase());
        return matchesFilter && matchesSearch;
    }));
    let activeCategoryCount = (categoryId) => items.filter((item) => item.category === categoryId && !item.done).length;

    onMount(() => {
        try {
            const saved = localStorage.getItem('groceryItems');
            if (saved) {
                const parsed = JSON.parse(saved);
                if (Array.isArray(parsed)) {
                    items = parsed.filter(
                        (item) => item && typeof item.id === 'string' && typeof item.name === 'string'
                    ).map((item) => ({
                        ...item,
                        done: Boolean(item.done),
                        category: categories.some((category) => category.id === item.category) ? item.category : 'other'
                    }));
                }
            }
        } catch (error) {
            console.warn('Could not load the saved grocery list.', error);
        }
        itemsLoaded = true;
    });

    $effect(() => {
        if (!itemsLoaded) return;
        try {
            localStorage.setItem('groceryItems', JSON.stringify(items));
        } catch (error) {
            console.warn('Could not save the grocery list.', error);
        }
    });

    function addItem(event) {
        event.preventDefault();
        const name = newItem.trim();
        if (!name) return;

        items = [...items, { id: crypto.randomUUID(), name, done: false, category: selectedCategory }];
        newItem = '';
    }

    function showCategory(categoryId) {
        selectedAisle = categoryId;
        selectedFilter = 'category';
    }

    function removeItem(id) {
        items = items.filter((item) => item.id !== id);
    }

    function clearCompleted() {
        items = items.filter((item) => !item.done);
    }
</script>

<main class="app-shell">
    <section class="grocery-card">
        <header class="hero">
            <div class="brand">
                <div class="brand-mark" aria-hidden="true">
                    <svg viewBox="0 0 24 24" fill="none">
                        <path d="M7 8.5h10l-1.2 9H8.2L7 8.5Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
                        <path d="M9.5 8.5V7a2.5 2.5 0 0 1 5 0v1.5M9 12.5h6" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/>
                    </svg>
                </div>
                <div>
                    <p class="eyebrow">THE MARKET EDITION</p>
                    <h1>Good things,<br />on your list.</h1>
                    <p class="hero-copy">A little planning makes every meal better.</p>
                </div>
            </div>
            <div class="hero-progress" aria-label={`${progress}% of your shopping completed`}>
                <div class="progress-ring" style={`--progress: ${progress}%`}>
                    <span>{progress}<small>%</small></span>
                </div>
                <div>
                    <strong>{remainingCount === 0 && items.length ? 'Basket full!' : items.length ? 'Your progress' : 'Start your basket'}</strong>
                    <span>{items.length ? `${remainingCount} ${remainingCount === 1 ? 'thing' : 'things'} to find` : 'Add your first item'}</span>
                </div>
            </div>
        </header>

        <div class="section-intro">
            <div>
                <p class="eyebrow">SHOP BY AISLE</p>
                <h2>What are we picking up?</h2>
            </div>
            <span class="total-pill">{items.length} {items.length === 1 ? 'item' : 'items'} total</span>
        </div>

        <form class="add-form" onsubmit={addItem}>
            <div class="input-wrap">
                <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
                    <path d="M12 5v14M5 12h14" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                </svg>
                <input
                    type="text"
                    bind:value={newItem}
                    placeholder="What do you need?"
                    aria-label="Grocery item"
                    maxlength="80"
                />
            </div>
            <label class="category-select-wrap">
                <span class="sr-only">Choose an aisle</span>
                <select bind:value={selectedCategory} aria-label="Choose an aisle">
                    {#each categories as category (category.id)}
                        <option value={category.id}>{category.icon} {category.label}</option>
                    {/each}
                </select>
            </label>
            <button class="add-button" type="submit" disabled={!newItem.trim()}>
                Add to list
                <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
                    <path d="m9 5 7 7-7 7" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
            </button>
        </form>

        <div class="aisles" aria-label="Filter by aisle">
            {#each categories as category (category.id)}
                <button
                    type="button"
                    class="aisle-card"
                    class:aisle-active={selectedFilter === 'category' && selectedAisle === category.id}
                    onclick={() => showCategory(category.id)}
                    aria-pressed={selectedFilter === 'category' && selectedAisle === category.id}
                >
                    <span class="aisle-icon">{category.icon}</span>
                    <span class="aisle-name">{category.label}</span>
                    <span class="aisle-count">{activeCategoryCount(category.id)}</span>
                </button>
            {/each}
        </div>

        <div class="list-heading">
            <div>
                <h2>Your basket</h2>
                <span>{completedCount} picked up · {remainingCount} to find</span>
            </div>
            {#if completedCount > 0}
                <button class="clear-button" type="button" onclick={clearCompleted}>Clear done</button>
            {/if}
        </div>

        <div class="list-tools">
            <div class="filter-tabs" role="group" aria-label="Filter items">
                <button type="button" class:filter-active={selectedFilter === 'all'} onclick={() => selectedFilter = 'all'}>All <span>{items.length}</span></button>
                <button type="button" class:filter-active={selectedFilter === 'to-get'} onclick={() => selectedFilter = 'to-get'}>To get <span>{remainingCount}</span></button>
                <button type="button" class:filter-active={selectedFilter === 'picked-up'} onclick={() => selectedFilter = 'picked-up'}>Picked up <span>{completedCount}</span></button>
            </div>
            <label class="search-wrap">
                <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><circle cx="10.8" cy="10.8" r="6.8" stroke="currentColor" stroke-width="1.8"/><path d="m16 16 4 4" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/></svg>
                <input type="search" bind:value={searchQuery} placeholder="Find an item" aria-label="Search items" />
            </label>
        </div>

        {#if items.length === 0}
            <div class="empty">
                <div class="empty-icon" aria-hidden="true">
                    <svg viewBox="0 0 24 24" fill="none">
                        <path d="M7 8.5h10l-1.2 9H8.2L7 8.5Z" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/>
                        <path d="M9.5 8.5V7a2.5 2.5 0 0 1 5 0v1.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
                    </svg>
                </div>
                <h3>Your list is ready</h3>
                <p>Add something above and your next shop starts here.</p>
            </div>
        {:else if visibleItems.length === 0}
            <div class="empty compact-empty">
                <h3>No matching items</h3>
                <p>Try another aisle, filter, or search.</p>
                <button type="button" class="reset-button" onclick={() => { selectedFilter = 'all'; searchQuery = ''; }}>Show everything</button>
            </div>
        {:else}
            <ul>
                {#each visibleItems as item (item.id)}
                    {@const category = categories.find((entry) => entry.id === item.category) ?? categories[4]}
                    <li class:completed={item.done}>
                        <label class="item-label">
                            <input type="checkbox" bind:checked={item.done} />
                            <span class="custom-checkbox" aria-hidden="true">
                                <svg viewBox="0 0 16 16" fill="none">
                                    <path d="m3.5 8 3 3 6-6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                                </svg>
                            </span>
                            <span class="item-name">{item.name}</span>
                        </label>
                        <span class="item-category">{category.icon} {category.label}</span>
                        <button class="remove-button" type="button" onclick={() => removeItem(item.id)} aria-label={`Remove ${item.name}`}>
                            <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
                                <path d="M8 8v10M12 8v10M16 8v10M5 5h14M9 5V3h6v2M7 5l1 16h8l1-16" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"/>
                            </svg>
                        </button>
                    </li>
                {/each}
            </ul>
        {/if}
    </section>
</main>

<style>
    :global(body) {
        margin: 0;
        min-width: 320px;
        background:
            radial-gradient(circle at 14% 12%, rgba(204, 223, 194, 0.55), transparent 24rem),
            radial-gradient(circle at 88% 82%, rgba(238, 208, 164, 0.42), transparent 24rem),
            #f7f7f2;
        color: #203127;
        font-family: "Google Sans", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }

    :global(*) {
        box-sizing: border-box;
    }

    :global(button), :global(input) {
        font: inherit;
    }

    .app-shell {
        min-height: 100vh;
        display: grid;
        place-items: center;
        padding: 48px 20px;
    }

    .grocery-card {
        width: min(680px, 100%);
        padding: 38px;
        background: rgba(255, 255, 252, 0.94);
        border: 1px solid rgba(32, 49, 39, 0.08);
        border-radius: 28px;
        box-shadow: 0 24px 60px rgba(49, 69, 55, 0.12), 0 3px 10px rgba(49, 69, 55, 0.04);
        backdrop-filter: blur(12px);
    }

    .brand {
        display: flex;
        align-items: center;
        gap: 14px;
    }

    .brand-mark {
        width: 50px;
        height: 50px;
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 16px;
        background: #dfeadd;
        color: #3f6b50;
        box-shadow: inset 0 0 0 1px rgba(63, 107, 80, 0.08);
    }

    .brand-mark svg {
        width: 27px;
        height: 27px;
    }

    .eyebrow {
        margin: 0 0 3px;
        color: #8a9a8f;
        font-size: 11px;
        font-weight: 800;
        letter-spacing: 0.16em;
    }

    h1 {
        margin: 0;
        color: #203127;
        font-family: Georgia, "Times New Roman", serif;
        font-size: clamp(30px, 5vw, 42px);
        line-height: 1;
        letter-spacing: -0.04em;
    }

    .add-form {
        display: grid;
        grid-template-columns: 1fr auto;
        gap: 10px;
        margin-bottom: 28px;
    }

    .input-wrap {
        min-width: 0;
        display: flex;
        align-items: center;
        gap: 10px;
        padding: 0 15px;
        border: 1px solid #dde3da;
        border-radius: 14px;
        background: white;
        transition: border-color 160ms ease, box-shadow 160ms ease;
    }

    .input-wrap:focus-within {
        border-color: #94aa99;
        box-shadow: 0 0 0 4px rgba(148, 170, 153, 0.13);
    }

    .input-wrap svg {
        width: 20px;
        flex: 0 0 auto;
        color: #93a196;
    }

    input[type="text"] {
        width: 100%;
        min-width: 0;
        height: 52px;
        border: 0;
        outline: 0;
        background: transparent;
        color: #203127;
        font-size: 15px;
    }

    input[type="text"]::placeholder {
        color: #a1aaa3;
    }

    .add-button {
        height: 52px;
        display: inline-flex;
        align-items: center;
        gap: 7px;
        padding: 0 17px;
        border: 0;
        border-radius: 14px;
        background: #315b43;
        color: white;
        font-size: 14px;
        font-weight: 800;
        cursor: pointer;
        box-shadow: 0 8px 18px rgba(49, 91, 67, 0.16);
        transition: transform 160ms ease, background 160ms ease, opacity 160ms ease;
    }

    .add-button svg {
        width: 17px;
    }

    .add-button:hover:not(:disabled) {
        background: #294d39;
        transform: translateY(-1px);
    }

    .add-button:disabled {
        opacity: 0.45;
        cursor: default;
        box-shadow: none;
    }

    .list-heading {
        display: flex;
        align-items: end;
        justify-content: space-between;
        margin-bottom: 10px;
    }

    .list-heading div {
        display: flex;
        align-items: baseline;
        gap: 9px;
    }

    .list-heading h2 {
        margin: 0;
        font-family: Georgia, "Times New Roman", serif;
        font-size: 21px;
    }

    .list-heading span {
        color: #9aa49d;
        font-size: 12px;
    }

    .clear-button {
        padding: 5px 0;
        border: 0;
        background: transparent;
        color: #849187;
        font-size: 12px;
        font-weight: 700;
        cursor: pointer;
    }

    .clear-button:hover {
        color: #3f6b50;
    }

    ul {
        margin: 0;
        padding: 0;
        list-style: none;
        display: grid;
        gap: 8px;
    }

    li {
        display: flex;
        align-items: center;
        justify-content: space-between;
        min-height: 64px;
        gap: 14px;
        padding: 8px 8px 8px 16px;
        border: 1px solid #e7ebe4;
        border-radius: 15px;
        background: #fff;
        transition: border-color 160ms ease, background 160ms ease, transform 160ms ease;
    }

    li:hover {
        border-color: #d9e1d6;
        transform: translateY(-1px);
    }

    li.completed {
        background: #f8faf6;
    }

    .item-label {
        min-width: 0;
        flex: 1;
        display: flex;
        align-items: center;
        gap: 12px;
        cursor: pointer;
    }

    .item-label input {
        position: absolute;
        width: 1px;
        height: 1px;
        overflow: hidden;
        opacity: 0;
    }

    .custom-checkbox {
        width: 23px;
        height: 23px;
        flex: 0 0 auto;
        display: grid;
        place-items: center;
        border: 1.5px solid #ccd4cb;
        border-radius: 7px;
        background: white;
        color: transparent;
        transition: all 160ms ease;
    }

    .custom-checkbox svg {
        width: 15px;
        height: 15px;
    }

    .item-label input:focus-visible + .custom-checkbox {
        outline: 3px solid rgba(148, 170, 153, 0.25);
        outline-offset: 2px;
    }

    .item-label input:checked + .custom-checkbox {
        border-color: #78977e;
        background: #78977e;
        color: white;
    }

    .item-name {
        overflow-wrap: anywhere;
        color: #354239;
        font-size: 15px;
        font-weight: 650;
        transition: color 160ms ease;
    }

    .completed .item-name {
        color: #9ba49e;
        text-decoration: line-through;
        text-decoration-thickness: 1px;
    }

    .remove-button {
        width: 42px;
        height: 42px;
        flex: 0 0 auto;
        display: grid;
        place-items: center;
        border: 0;
        border-radius: 11px;
        background: transparent;
        color: #abb3ad;
        cursor: pointer;
        transition: background 160ms ease, color 160ms ease;
    }

    .remove-button svg {
        width: 20px;
        height: 20px;
    }

    .remove-button:hover {
        background: #fff1ed;
        color: #c16f5c;
    }

    .empty {
        min-height: 230px;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        border: 1px dashed #dfe5dc;
        border-radius: 16px;
        background: #fbfcf8;
        text-align: center;
    }

    .empty-icon {
        width: 52px;
        height: 52px;
        display: grid;
        place-items: center;
        margin-bottom: 12px;
        border-radius: 50%;
        background: #edf3ea;
        color: #79917e;
    }

    .empty-icon svg {
        width: 28px;
    }

    .empty h3 {
        margin: 0 0 5px;
        font-family: Georgia, "Times New Roman", serif;
        font-size: 18px;
    }

    .empty p {
        margin: 0;
        color: #929d95;
        font-size: 13px;
    }

    @media (max-width: 480px) {
        .app-shell {
            align-items: start;
            padding: 14px;
        }

        .grocery-card {
            padding: 22px 16px 18px;
            border-radius: 22px;
        }

        .brand-mark {
            width: 44px;
            height: 44px;
            border-radius: 14px;
        }

        .add-form {
            grid-template-columns: 1fr 52px;
        }

        .add-button {
            width: 52px;
            justify-content: center;
            padding: 0;
            font-size: 0;
        }

        .add-button svg {
            width: 19px;
        }

        li {
            min-height: 58px;
        }
    }

    .app-shell {
        background:
            radial-gradient(ellipse at 8% 6%, rgba(231, 173, 101, 0.18), transparent 30rem),
            radial-gradient(ellipse at 94% 84%, rgba(100, 146, 111, 0.16), transparent 28rem),
            #f5f1e8;
        padding: 54px 24px;
    }

    .grocery-card {
        width: min(820px, 100%);
        padding: 0 42px 38px;
        overflow: hidden;
        border: 1px solid rgba(47, 67, 52, 0.09);
        border-radius: 30px;
        background: #fffefa;
        box-shadow: 0 30px 90px rgba(48, 62, 47, 0.13);
    }

    .hero {
        min-height: 235px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 20px;
        margin: 0 -42px 32px;
        padding: 34px 42px;
        background:
            radial-gradient(circle at 85% 4%, rgba(195, 216, 159, 0.2), transparent 16rem),
            linear-gradient(120deg, #1d3c2c, #315c40 65%, #3d6947);
        color: #fffdf4;
    }

    .brand {
        gap: 16px;
    }

    .brand-mark {
        width: 52px;
        height: 52px;
        flex: 0 0 auto;
        border: 1px solid rgba(255, 255, 255, 0.15);
        border-radius: 17px;
        background: rgba(255, 255, 255, 0.12);
        color: #edf2d7;
        box-shadow: none;
    }

    .eyebrow {
        color: #a9c49c;
    }

    h1 {
        color: #fffdf4;
        font-size: clamp(32px, 5vw, 46px);
        line-height: 1.02;
    }

    .hero-copy {
        margin: 10px 0 0;
        color: rgba(255, 253, 244, 0.72);
        font-size: 13px;
    }

    .hero-progress {
        display: flex;
        align-items: center;
        gap: 13px;
        min-width: 160px;
        padding: 13px 15px;
        border: 1px solid rgba(255, 255, 255, 0.13);
        border-radius: 18px;
        background: rgba(9, 29, 19, 0.2);
        backdrop-filter: blur(8px);
    }

    .hero-progress > div:last-child {
        display: grid;
        gap: 4px;
    }

    .hero-progress strong {
        font-size: 12px;
        white-space: nowrap;
    }

    .hero-progress span:not(.progress-ring span) {
        color: rgba(255, 253, 244, 0.68);
        font-size: 11px;
        white-space: nowrap;
    }

    .progress-ring {
        width: 48px;
        height: 48px;
        display: grid;
        place-items: center;
        flex: 0 0 auto;
        border-radius: 50%;
        background: conic-gradient(#d5e5ad var(--progress), rgba(255,255,255,.2) 0);
        position: relative;
    }

    .progress-ring::before {
        position: absolute;
        inset: 4px;
        border-radius: 50%;
        background: #315c40;
        content: '';
    }

    .progress-ring span {
        z-index: 1;
        color: white;
        font-size: 13px;
        font-weight: 800;
    }

    .progress-ring small {
        font-size: 8px;
    }

    .section-intro {
        display: flex;
        align-items: end;
        justify-content: space-between;
        gap: 12px;
        margin-bottom: 15px;
    }

    .section-intro .eyebrow {
        margin-bottom: 5px;
        color: #8d9d89;
        font-size: 10px;
    }

    .section-intro h2 {
        margin: 0;
        color: #263b2d;
        font-family: Georgia, 'Times New Roman', serif;
        font-size: 23px;
        letter-spacing: -0.025em;
    }

    .total-pill {
        padding: 7px 10px;
        border-radius: 999px;
        background: #f0f3e9;
        color: #6c806b;
        font-size: 11px;
        font-weight: 750;
        white-space: nowrap;
    }

    .add-form {
        grid-template-columns: minmax(0, 1fr) auto auto;
        gap: 9px;
        margin-bottom: 19px;
    }

    .input-wrap, .category-select-wrap {
        border-color: #e6e5d9;
        border-radius: 13px;
        background: #fff;
    }

    .input-wrap {
        box-shadow: 0 2px 6px rgba(44, 58, 45, 0.025);
    }

    .input-wrap:focus-within, .category-select-wrap:focus-within {
        border-color: #8da78d;
        box-shadow: 0 0 0 4px rgba(105, 139, 103, 0.12);
    }

    .category-select-wrap {
        display: flex;
        align-items: center;
        padding: 0 12px;
        border: 1px solid #e6e5d9;
    }

    .category-select-wrap select {
        max-width: 116px;
        height: 48px;
        border: 0;
        outline: 0;
        background: transparent;
        color: #53634f;
        font-size: 12px;
        font-weight: 700;
        cursor: pointer;
    }

    .add-button {
        height: 50px;
        border-radius: 13px;
        background: #d97742;
        box-shadow: 0 7px 16px rgba(187, 99, 52, 0.2);
        white-space: nowrap;
    }

    .add-button:hover:not(:disabled) {
        background: #bd6032;
    }

    .aisles {
        display: grid;
        grid-template-columns: repeat(5, minmax(0, 1fr));
        gap: 9px;
        margin-bottom: 29px;
    }

    .aisle-card {
        min-width: 0;
        display: grid;
        grid-template-columns: 1fr auto;
        align-items: center;
        gap: 7px 5px;
        padding: 11px 12px;
        border: 1px solid #edede3;
        border-radius: 14px;
        background: #fff;
        color: #576653;
        text-align: left;
        cursor: pointer;
        transition: transform 150ms ease, border-color 150ms ease, background 150ms ease;
    }

    .aisle-card:hover {
        transform: translateY(-2px);
        border-color: #cdd9c7;
    }

    .aisle-card.aisle-active {
        border-color: #7d9d77;
        background: #f1f5ec;
        box-shadow: inset 0 0 0 1px #7d9d77;
    }

    .aisle-icon {
        grid-column: 1 / -1;
        font-size: 18px;
        line-height: 1;
    }

    .aisle-name {
        overflow: hidden;
        font-size: 11px;
        font-weight: 750;
        text-overflow: ellipsis;
    }

    .aisle-count {
        min-width: 19px;
        padding: 3px 5px;
        border-radius: 999px;
        background: #f2f1e9;
        color: #788273;
        font-size: 10px;
        font-weight: 800;
        text-align: center;
    }

    .list-heading {
        align-items: center;
        margin-bottom: 13px;
    }

    .list-heading h2 {
        color: #263b2d;
        font-size: 23px;
    }

    .list-heading span {
        color: #8c9588;
        font-size: 11px;
    }

    .clear-button {
        color: #b26e4d;
    }

    .list-tools {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 12px;
        margin-bottom: 12px;
    }

    .filter-tabs {
        display: flex;
        align-items: center;
        gap: 4px;
        padding: 4px;
        border-radius: 12px;
        background: #f3f2eb;
    }

    .filter-tabs button {
        display: inline-flex;
        align-items: center;
        gap: 5px;
        padding: 7px 9px;
        border: 0;
        border-radius: 9px;
        background: transparent;
        color: #818a7d;
        font-size: 11px;
        font-weight: 700;
        cursor: pointer;
    }

    .filter-tabs button span {
        color: #9aa194;
        font-size: 10px;
    }

    .filter-tabs button.filter-active {
        background: white;
        color: #37583c;
        box-shadow: 0 1px 3px rgba(40, 50, 37, 0.1);
    }

    .search-wrap {
        min-width: 150px;
        display: flex;
        align-items: center;
        gap: 7px;
        padding: 0 10px;
        border: 1px solid #e9e9df;
        border-radius: 10px;
        background: white;
        color: #9aa194;
    }

    .search-wrap svg {
        width: 16px;
        flex: 0 0 auto;
    }

    .search-wrap input {
        width: 100%;
        height: 34px;
        border: 0;
        outline: 0;
        background: transparent;
        color: #354239;
        font-size: 11px;
    }

    li {
        min-height: 60px;
        padding-left: 13px;
        border-color: #eeeee6;
        border-radius: 13px;
        box-shadow: 0 2px 7px rgba(49, 62, 45, 0.025);
    }

    .item-label {
        gap: 10px;
    }

    .item-name {
        font-size: 13px;
    }

    .item-category {
        padding: 6px 8px;
        border-radius: 999px;
        background: #f5f3e9;
        color: #7b806b;
        font-size: 10px;
        font-weight: 750;
        white-space: nowrap;
    }

    .completed .item-category {
        opacity: 0.6;
    }

    .empty {
        min-height: 190px;
        border-color: #e7e9dd;
        background: #fafaf4;
    }

    .empty-icon {
        background: #f1f2e7;
    }

    .empty h3 {
        color: #344a36;
    }

    .compact-empty {
        min-height: 150px;
    }

    .compact-empty p {
        margin: 6px 0 12px;
    }

    .reset-button {
        padding: 7px 11px;
        border: 0;
        border-radius: 9px;
        background: #315b43;
        color: white;
        font-size: 11px;
        font-weight: 700;
        cursor: pointer;
    }

    .sr-only {
        position: absolute;
        width: 1px;
        height: 1px;
        overflow: hidden;
        clip: rect(0, 0, 0, 0);
        white-space: nowrap;
        clip-path: inset(50%);
    }

    @media (max-width: 620px) {
        .app-shell {
            padding: 18px 12px;
        }

        .grocery-card {
            padding: 0 20px 24px;
            border-radius: 23px;
        }

        .hero {
            position: relative;
            min-height: auto;
            margin: 0 -20px 25px;
            padding: 27px 20px 24px;
        }

        .hero .brand {
            width: 100%;
            align-items: flex-start;
        }

        .hero .brand-mark {
            display: none;
        }

        .hero .brand > div:last-child {
            padding-right: 47px;
        }

        .hero-progress {
            position: absolute;
            top: 21px;
            right: 18px;
            padding: 0;
            border: 0;
            background: transparent;
        }

        .hero-progress {
            min-width: 0;
            padding: 9px;
        }

        .hero-progress > div:last-child {
            display: none;
        }

        .progress-ring {
            width: 42px;
            height: 42px;
        }

        .add-form {
            grid-template-columns: minmax(0, 1fr) auto;
        }

        .add-button {
            width: auto;
            padding: 0 12px;
            font-size: 11px;
        }

        .input-wrap {
            grid-column: 1 / -1;
        }

        .category-select-wrap {
            min-width: 0;
            justify-content: center;
        }

        .category-select-wrap select {
            max-width: 100%;
        }

        .aisles {
            gap: 6px;
            margin-bottom: 24px;
        }

        .aisle-card {
            position: relative;
            display: flex;
            flex-direction: column;
            justify-content: center;
            gap: 7px;
            padding: 9px 4px;
            text-align: center;
        }

        .aisle-name {
            max-width: 100%;
            font-size: 9px;
        }

        .aisle-count {
            position: absolute;
            top: 3px;
            right: 3px;
            min-width: 15px;
            padding: 2px 3px;
            font-size: 8px;
        }

        .list-tools {
            align-items: stretch;
            flex-direction: column-reverse;
        }

        .search-wrap {
            width: 100%;
        }

        .filter-tabs {
            justify-content: space-between;
        }

        .filter-tabs button {
            flex: 1;
            justify-content: center;
            padding: 8px 5px;
            font-size: 10px;
        }

        .item-category {
            display: none;
        }
    }

    @media (max-width: 380px) {
        .brand {
            gap: 10px;
        }

        .brand-mark {
            width: 42px;
            height: 42px;
        }

        h1 {
            font-size: 30px;
        }

        .section-intro h2 {
            font-size: 20px;
        }
    }
</style>