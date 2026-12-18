<script lang="ts">
  let open = false;
  const links = [
    { label: "Collections", href: "/collections" },
    { label: "Lookbook", href: "/lookbook" },
    { label: "Craft", href: "/craft" },
    { label: "Menswear", href: "/collections/menswear" },
    { label: "Womenswear", href: "/collections/womenswear" },
    { label: "Bespoke", href: "/bespoke" },
    { label: "Our story", href: "/about" }
  ];
</script>

<header class="site-header">
  <a class="wordmark display-type" href="/" aria-label="Wakanda Stitches home">WAKANDA<br />STITCHES<span>®</span></a>
  <nav class:open aria-label="Main navigation">
    {#each links as link}<a href={link.href} onclick={() => open = false}>{link.label}</a>{/each}
    <a class="mobile-consult" href="/contact">Book a consultation ↗</a>
  </nav>
  <a class="header-cta" href="/contact">Book a consultation <span>↗</span></a>
  <button class="menu-toggle" aria-label={open ? "Close menu" : "Open menu"} aria-expanded={open} onclick={() => open = !open}>
    <span></span><span></span>
  </button>
</header>

<style>
  .site-header{height:92px;padding:0 clamp(1.2rem,5vw,5.5rem);display:flex;align-items:center;justify-content:space-between;gap:2rem;border-bottom:1px solid var(--line);position:relative;z-index:20;background:var(--ivory)}
  .wordmark{font-size:1.05rem;line-height:.82;flex-shrink:0}.wordmark span{font:500 .48rem Arial,sans-serif;vertical-align:top;margin-left:.2rem}
  nav{display:flex;align-items:center;gap:clamp(1.2rem,3vw,3.3rem)}nav a,.header-cta{font-size:.7rem;transition:opacity .2s ease}nav a:hover,.header-cta:hover{opacity:.55}
  .header-cta{border-bottom:1px solid var(--ink);padding-bottom:.5rem;white-space:nowrap}.header-cta span{margin-left:1.1rem}
  .menu-toggle,.mobile-consult{display:none}
  @media(max-width:760px){
    .site-header{height:78px}.header-cta{display:none}
    .menu-toggle{display:flex;width:42px;height:42px;border:0;background:transparent;flex-direction:column;justify-content:center;gap:6px;align-items:center;cursor:pointer}
    .menu-toggle span{width:22px;height:1px;background:var(--ink);transition:transform .2s}
    nav{display:none;position:absolute;top:77px;left:0;right:0;padding:2rem 1.3rem 2.5rem;background:var(--ivory);border-bottom:1px solid var(--line);align-items:flex-start;gap:1.45rem;flex-direction:column}
    nav.open{display:flex}nav a{font-size:1rem}.mobile-consult{display:block!important;margin-top:.6rem;padding-top:1rem;border-top:1px solid var(--line);width:100%}
  }
  @media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style>