<!-- Logic Section -->
<script>
  import { menuLinks } from '../data/links.js';
  let menuOverlay;

  function openMenu() {
    menuOverlay.showModal();
  }

  function closeMenu() {
    menuOverlay.close();
  }

  function handleBackdropClick(event) {
    if (event.target === menuOverlay) closeMenu();
  }
</script>

<!-- Button Section -->
<button class="menu-button" onclick={openMenu} aria-haspopup="dialog">
  <span class="pause-icon" aria-hidden="true">
    <span></span>
    <span></span>
  </span>
  Menu
</button>

<!-- Dialog Section -->
<dialog bind:this={menuOverlay} onclick={handleBackdropClick}>
  <nav>
    {#each menuLinks as link}
      <a class="menu-option" href={link.href}>{link.label}</a>
    {/each}
  </nav>
  <button class="menu-option close-button" onclick={closeMenu}>Close</button>
</dialog>

<!-- Style Section-->
 <style>
    dialog {
        background: var(--color-surface);
        color: var(--color-text);
        border: 3px solid var(--color-line);
        border-radius: 0.75rem;
        margin: auto auto var(--space-page) var(--space-page);
    }
    dialog::backdrop {
      background: rgb(0 0 0 / 0.7);
    }
    nav {
        display: flex;
        flex-direction: column;
        gap: 1rem;
        align-items: center;
    }
    .close-button {
      margin-top: 1rem;
    }
    .menu-button {
      position: fixed;
      top: 1.5rem;
      right: 1.5rem;
      z-index: 10;
      display: flex;
      align-items: center;
      gap: 0.6rem;
      padding: 0.4rem 1rem;
      background: color-mix(in srgb, var(--color-surface) 50%, transparent);
      border: 1px solid var(--color-line);
      border-radius: 999px;
      color: var(--color-text);
      text-transform: uppercase;
      letter-spacing: 0.08em;
      cursor: pointer;
      backdrop-filter: blur(8px);
    }

    .menu-button:hover,
    .menu-button:focus-visible {
      background: var(--color-highlight);
    }

    .pause-icon {
      display: flex;
      gap: 3px;
    }

    .pause-icon span {
      width: 3px;
      height: 0.9rem;
      background: currentColor;
      border-radius: 1px;
    }
 </style>