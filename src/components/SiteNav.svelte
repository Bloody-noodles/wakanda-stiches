<script lang="ts">
  import { onMount } from "svelte";

  let open = false;
  let currentPath = "";

  const links = [
    { label: "Collections", href: "/collections" },
    { label: "Lookbook", href: "/lookbook" },
    { label: "Craft", href: "/craft" },
    { label: "Menswear", href: "/collections/menswear" },
    { label: "Womenswear", href: "/collections/womenswear" },
    { label: "Occasionwear", href: "/collections/occasionwear" },
    { label: "Bespoke", href: "/bespoke" },
    { label: "Our story", href: "/about" }
  ];

  onMount(() => {
    currentPath = window.location.pathname;
    const closeOnEscape = (event: KeyboardEvent) => {
      if (event.key === "Escape" && open) {
        open = false;
        document.querySelector<HTMLButtonElement>(".menu-toggle")?.focus();
      }
    };
    const closeOnDesktop = () => {
      if (window.innerWidth > 1080) open = false;
    };
    window.addEventListener("keydown", closeOnEscape);
    window.addEventListener("resize", closeOnDesktop);
    return () => {
      window.removeEventListener("keydown", closeOnEscape);
      window.removeEventListener("resize", closeOnDesktop);
    };
  });

  function closeMenu() {
    open = false;
  }
</script>

<header class="site-header">
  <a class="wordmark display-type" href="/" aria-label="Wakanda Stitches home">WAKANDA<br />STITCHES<span>®</span></a>
  <nav id="primary-navigation" class:open aria-label="Main navigation">
    {#each links as link}
      <a href={link.href} aria-current={currentPath === link.href || (link.href === "/collections" && currentPath.startsWith("/collections/")) ? "page" : undefined} onclick={closeMenu}>{link.label}</a>
    {/each}
    <a class="mobile-consult" href="/contact" onclick={closeMenu}>Book a consultation ↗</a>
  </nav>
  <a class="header-cta" href="/contact">Book a consultation <span>↗</span></a>
  <button class="menu-toggle" aria-label={open ? "Close menu" : "Open menu"} aria-expanded={open} aria-controls="primary-navigation" onclick={() => open = !open}>
    <span></span><span></span>
  </button>
</header>

<style>
  .site-header{height:92px;padding:0 clamp(1.2rem,5vw,5.5rem);display:flex;align-items:center;justify-content:space-between;gap:2rem;border-bottom:1px solid var(--line);position:relative;z-index:20;background:var(--ivory)}
  .wordmark{font-size:1.05rem;line-height:.82;flex-shrink:0}.wordmark span{font:500 .48rem Arial,sans-serif;vertical-align:top;margin-left:.2rem}
  nav{display:flex;align-items:center;gap:clamp(1.2rem,3vw,3.3rem)}nav a,.header-cta{font-size:.7rem;transition:opacity .2s ease}
  nav a:hover,.header-cta:hover{opacity:.55}
  nav a:focus-visible,.header-cta:focus-visible,.menu-toggle:focus-visible{outline:2px solid var(--forest);outline-offset:5px}
  nav a[aria-current="page"]{text-decoration:underline;text-decoration-thickness:1px;text-underline-offset:5px}
  .header-cta{border-bottom:1px solid var(--ink);padding-bottom:.5rem;white-space:nowrap}.header-cta span{margin-left:1.1rem}
  .menu-toggle,.mobile-consult{display:none}
  @media(max-width:1080px){
    .site-header{height:78px}.header-cta{display:none}
    .menu-toggle{display:flex;width:42px;height:42px;border:0;background:transparent;flex-direction:column;justify-content:center;gap:6px;align-items:center;cursor:pointer}
    .menu-toggle span{width:22px;height:1px;background:var(--ink);transition:transform .2s}
    .menu-toggle[aria-expanded="true"] span:first-child{transform:translateY(3.5px) rotate(45deg)}
    .menu-toggle[aria-expanded="true"] span:last-child{transform:translateY(-3.5px) rotate(-45deg)}
    nav{display:none;position:absolute;top:77px;left:0;right:0;padding:2rem 1.3rem 2.5rem;background:var(--ivory);border-bottom:1px solid var(--line);align-items:flex-start;gap:1.45rem;flex-direction:column}
    nav.open{display:flex}nav a{font-size:1rem}.mobile-consult{display:block!important;margin-top:.6rem;padding-top:1rem;border-top:1px solid var(--line);width:100%}
  }
  @media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
