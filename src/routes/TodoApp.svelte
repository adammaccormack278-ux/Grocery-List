<script>
    import { onMount } from 'svelte';

    let newItem = $state('');
    let items = $state([]);
    let itemsLoaded = $state(false);
    let remainingCount = $derived(items.filter((item) => !item.done).length);
    let completedCount = $derived(items.length - remainingCount);
    let progress = $derived(items.length ? Math.round((completedCount / items.length) * 100) : 0);

    onMount(() => {
        try {
            const saved = localStorage.getItem('groceryItems');
            if (saved) {
                const parsed = JSON.parse(saved);
                if (Array.isArray(parsed)) {
                    items = parsed.filter(
                        (item) => item && typeof item.id === 'string' && typeof item.name === 'string'
                    ).map((item) => ({ ...item, done: Boolean(item.done) }));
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

        items = [...items, { id: crypto.randomUUID(), name, done: false }];
        newItem = '';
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
        <header class="header">
            <div class="brand">
                <div class="brand-mark" aria-hidden="true">
                    <svg viewBox="0 0 24 24" fill="none">
                        <path d="M7 8.5h10l-1.2 9H8.2L7 8.5Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
                        <path d="M9.5 8.5V7a2.5 2.5 0 0 1 5 0v1.5M9 12.5h6" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/>
                    </svg>
                </div>
                <div>
                    <p class="eyebrow">WEEKLY SHOP</p>
                    <h1>Grocery List</h1>
                </div>
            </div>
            <div class="date-pill">
                <span class="status-dot"></span>
                Live list
            </div>
        </header>

        <div class="progress-panel">
            <div class="progress-copy">
                <div>
                    <strong>{remainingCount === 0 && items.length ? 'All done!' : 'Your shopping'}</strong>
                    <span>{completedCount} of {items.length} items picked up</span>
                </div>
                <b>{progress}%</b>
            </div>
            <div class="progress-track" role="progressbar" aria-valuemin="0" aria-valuemax="100" aria-valuenow={progress}>
                <div class="progress-fill" style={`width: ${progress}%`}></div>
            </div>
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
                />
            </div>
            <button class="add-button" type="submit" disabled={!newItem.trim()}>
                Add item
                <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
                    <path d="m9 5 7 7-7 7" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
            </button>
        </form>

        <div class="list-heading">
            <div>
                <h2>Items</h2>
                <span>{items.length} {items.length === 1 ? 'item' : 'items'}</span>
            </div>
            {#if completedCount > 0}
                <button class="clear-button" type="button" onclick={clearCompleted}>Clear picked up</button>
            {/if}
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
                <p>Add an item to start planning this week’s shop.</p>
            </div>
        {:else}
            <ul>
                {#each items as item (item.id)}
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

    .header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-bottom: 28px;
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

    .date-pill {
        display: flex;
        align-items: center;
        gap: 8px;
        padding: 9px 12px;
        border: 1px solid #e5e9e2;
        border-radius: 999px;
        background: #fbfcf9;
        color: #6f7d74;
        font-size: 13px;
        font-weight: 700;
    }

    .status-dot {
        width: 7px;
        height: 7px;
        border-radius: 50%;
        background: #79a780;
        box-shadow: 0 0 0 4px #edf4ed;
    }

    .progress-panel {
        margin-bottom: 18px;
        padding: 16px 18px 17px;
        border: 1px solid #e9ece5;
        border-radius: 18px;
        background: #fafbf7;
    }

    .progress-copy {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-bottom: 12px;
    }

    .progress-copy div {
        display: flex;
        flex-direction: column;
        gap: 3px;
    }

    .progress-copy strong {
        font-size: 14px;
    }

    .progress-copy span {
        color: #89958d;
        font-size: 12px;
    }

    .progress-copy b {
        color: #5f8068;
        font-size: 13px;
    }

    .progress-track {
        height: 7px;
        overflow: hidden;
        border-radius: 999px;
        background: #e8ede5;
    }

    .progress-fill {
        height: 100%;
        border-radius: inherit;
        background: linear-gradient(90deg, #759c7c, #98b89e);
        transition: width 240ms ease;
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

        .header {
            margin-bottom: 20px;
        }

        .brand-mark {
            width: 44px;
            height: 44px;
            border-radius: 14px;
        }

        .date-pill {
            display: none;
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
</style>