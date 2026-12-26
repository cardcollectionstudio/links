<script lang="ts">
  import ProfileHeader from "$lib/components/ProfileHeader.svelte";
  import LinkButton from "$lib/components/LinkButton.svelte";

  const indonesiaLinks = [
    {
      href: "https://id.shp.ee/uSs9odoq",
      iconSrc: "/images/icons/shopee.png",
      iconTile: "shopee" as const,
      label: "Shopee",
      subtitle: "Official store",
    },
    {
      href: "https://tk.tokopedia.com/ZSV5Sxf3J",
      iconSrc: "/images/icons/tokopedia.png",
      iconTile: "tokopedia" as const,
      label: "Tokopedia",
      subtitle: "Official store",
    },
  ];

  const socialLinks = [
    {
      href: "https://www.instagram.com/cardcollectionstudio",
      iconKind: "instagram" as const,
      iconTile: "instagram" as const,
      label: "Instagram",
      subtitle: "@cardcollectionstudio",
    },
  ];
</script>

<div class="shell">
  <div class="ambient" aria-hidden="true"></div>

  <main class="container">
    <ProfileHeader />

    <nav class="cards" aria-label="Card Collection Studio links">
      <div class="store-card">
        <div class="preview-well" aria-hidden="true">
          <div class="fan">
            <div class="sleeve sleeve--left">
              <div class="sleeve__frame">
                <img
                  class="sleeve__img sleeve__img--left"
                  src="/images/hero.jpg"
                  alt=""
                  width="960"
                  height="480"
                />
                <span class="sleeve__sheen"></span>
              </div>
            </div>
            <div class="sleeve sleeve--center">
              <div class="sleeve__frame">
                <img
                  class="sleeve__img sleeve__img--center"
                  src="/images/hero.jpg"
                  alt=""
                  width="960"
                  height="480"
                />
                <span class="sleeve__sheen"></span>
              </div>
            </div>
            <div class="sleeve sleeve--right">
              <div class="sleeve__frame">
                <img
                  class="sleeve__img sleeve__img--right"
                  src="/images/hero.jpg"
                  alt=""
                  width="960"
                  height="480"
                />
                <span class="sleeve__sheen"></span>
              </div>
            </div>
          </div>
        </div>

        <div class="store-meta">
          <a
            class="primary-btn"
            href="https://cardcollectionstudio.shop"
            target="_blank"
            rel="noopener noreferrer"
          >
            <span class="primary-icon" aria-hidden="true">
              <svg
                width="20"
                height="20"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.9"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4Z" />
                <path d="M3 6h18" />
                <path d="M16 10a4 4 0 0 1-8 0" />
              </svg>
            </span>
            <span class="primary-text">
              <span class="primary-label">Official Store</span>
              <span class="primary-sub"
                >Coming soon &middot; Canada &amp; US</span
              >
            </span>
            <span class="btn-arrow" aria-hidden="true">
              <svg
                width="16"
                height="16"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2.1"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <path d="M5 12h14" />
                <path d="m12 5 7 7-7 7" />
              </svg>
            </span>
          </a>
        </div>
      </div>

      <div class="panel">
        <h2 class="group-label">Indonesia</h2>
        <div class="rows">
          {#each indonesiaLinks as link}
            <LinkButton {...link} />
          {/each}
        </div>
      </div>

      <div class="panel">
        <h2 class="group-label">Follow</h2>
        <div class="rows">
          {#each socialLinks as link}
            <LinkButton {...link} />
          {/each}
        </div>
      </div>
    </nav>
  </main>

  <footer class="footer">
    <div class="footer-inner">
      <a class="footer-link" href="mailto:support@cardcollectionstudio.shop">
        support@cardcollectionstudio.shop
      </a>
      <div class="footer-divider" aria-hidden="true"></div>
      <p class="copyright">&copy; 2026 Card Collection Studio</p>
    </div>
  </footer>
</div>

<style>
  :global(html) {
    color-scheme: light;
    background-color: #fcfbfd;
  }

  :global(body) {
    margin: 0;
    padding: 0;
    background-color: #fcfbfd;
    color: #262942;
    font-family: "Plus Jakarta Sans", system-ui, sans-serif;
    font-weight: 400;
    line-height: 1.5;
    min-height: 100dvh;
  }

  .shell {
    position: relative;
    min-height: 100dvh;
    width: 100%;
    display: flex;
    flex-direction: column;
    overflow-x: clip;
  }

  .ambient {
    position: absolute;
    inset: 0 0 auto 0;
    height: 36rem;
    pointer-events: none;
    background:
      radial-gradient(
        circle at 22% 18%,
        rgba(212, 217, 244, 0.78),
        transparent 52%
      ),
      radial-gradient(
        circle at 78% 28%,
        rgba(242, 214, 230, 0.68),
        transparent 54%
      );
    filter: blur(28px);
    -webkit-mask-image: linear-gradient(
      to bottom,
      #000000 58%,
      transparent 100%
    );
    mask-image: linear-gradient(to bottom, #000000 58%, transparent 100%);
    z-index: 0;
  }

  .container {
    position: relative;
    z-index: 1;
    width: 100%;
    max-width: 28rem;
    margin: 0 auto;
    padding: 2.75rem 1.25rem 2.75rem;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .cards {
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .store-card {
    background: #ffffff;
    border: 1px solid #e2e0ec;
    border-radius: 16px;
    padding: 1rem;
    display: flex;
    flex-direction: column;
    gap: 1rem;
    box-shadow: 0 8px 24px -12px rgba(46, 53, 90, 0.14);
    animation: cardIn 0.36s ease 0.06s backwards;
  }

  .preview-well {
    position: relative;
    height: 11.5rem;
    border-radius: 12px;
    background:
      radial-gradient(
        circle at 25% 30%,
        rgba(212, 217, 244, 0.65),
        transparent 60%
      ),
      radial-gradient(
        circle at 78% 68%,
        rgba(242, 214, 230, 0.58),
        transparent 62%
      ),
      #f4f2f8;
    border: 1px solid #eceaf3;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
  }

  .fan {
    position: relative;
    display: grid;
    place-items: center;
    width: 100%;
    height: 100%;
  }

  .sleeve {
    position: absolute;
    width: 5.75rem;
    aspect-ratio: 66 / 91;
    transition: transform 0.25s ease;
  }

  .sleeve__frame {
    position: relative;
    width: 100%;
    height: 100%;
    padding: 3px;
    border-radius: 9px;
    background: linear-gradient(
      155deg,
      rgba(255, 255, 255, 0.96),
      rgba(229, 231, 240, 0.92)
    );
    box-shadow:
      0 18px 30px -12px rgba(38, 41, 66, 0.42),
      0 6px 12px -4px rgba(38, 41, 66, 0.2),
      inset 0 0 0 1px rgba(255, 255, 255, 0.9);
    overflow: hidden;
  }

  .sleeve__img {
    display: block;
    width: 100%;
    height: 100%;
    border-radius: 6px;
    object-fit: cover;
  }

  .sleeve__img--left {
    object-position: 0% 50%;
  }

  .sleeve__img--center {
    object-position: 50% 50%;
  }

  .sleeve__img--right {
    object-position: 100% 50%;
  }

  .sleeve__sheen {
    position: absolute;
    inset: 3px;
    border-radius: 6px;
    background: linear-gradient(
      125deg,
      rgba(255, 255, 255, 0.24) 0%,
      rgba(255, 255, 255, 0.04) 36%,
      transparent 52%
    );
    pointer-events: none;
  }

  .sleeve--left {
    z-index: 1;
    transform: translateX(-56%) translateY(6%) rotate(-12deg) scale(0.92);
  }

  .sleeve--center {
    z-index: 3;
    transform: translateY(-2%);
  }

  .sleeve--right {
    z-index: 2;
    transform: translateX(56%) translateY(6%) rotate(12deg) scale(0.92);
  }

  @media (hover: hover) and (prefers-reduced-motion: no-preference) {
    .store-card:hover .sleeve--left {
      transform: translateX(-64%) translateY(7%) rotate(-14deg) scale(0.92);
    }

    .store-card:hover .sleeve--center {
      transform: translateY(-5%) scale(1.03);
    }

    .store-card:hover .sleeve--right {
      transform: translateX(64%) translateY(7%) rotate(14deg) scale(0.92);
    }
  }

  .store-meta {
    display: flex;
    flex-direction: column;
  }

  .primary-btn {
    display: flex;
    align-items: center;
    gap: 0.875rem;
    width: 100%;
    min-height: 4rem;
    padding: 0.8125rem 1rem;
    border-radius: 8px;
    background-color: #2e355a;
    color: #ffffff;
    font-family: "Plus Jakarta Sans", system-ui, sans-serif;
    text-decoration: none;
    box-sizing: border-box;
    transition:
      background-color 0.16s ease,
      transform 0.16s ease,
      box-shadow 0.16s ease;
  }

  .primary-btn:hover {
    background-color: #222745;
    transform: translateY(-1px);
    box-shadow: 0 10px 22px -12px rgba(46, 53, 90, 0.55);
  }

  .primary-btn:focus-visible {
    outline: 2px solid #2e355a;
    outline-offset: 3px;
  }

  .primary-icon {
    flex-shrink: 0;
    width: 2.5rem;
    height: 2.5rem;
    border-radius: 10px;
    background-color: rgba(255, 255, 255, 0.14);
    color: #ffffff;
    display: grid;
    place-items: center;
  }

  .primary-text {
    display: flex;
    flex-direction: column;
    min-width: 0;
    flex: 1;
    text-align: left;
    gap: 0.125rem;
  }

  .primary-label {
    font-size: 0.96875rem;
    font-weight: 600;
    line-height: 1.25;
    letter-spacing: -0.01em;
    color: #ffffff;
  }

  .primary-sub {
    font-size: 0.8125rem;
    font-weight: 400;
    line-height: 1.3;
    color: #dce1f5;
  }

  .btn-arrow {
    display: grid;
    place-items: center;
    width: 2rem;
    height: 2rem;
    border-radius: 8px;
    background-color: rgba(255, 255, 255, 0.14);
    color: #ffffff;
    flex-shrink: 0;
    transition:
      background-color 0.18s ease,
      transform 0.18s ease;
  }

  .primary-btn:hover .btn-arrow {
    background-color: rgba(255, 255, 255, 0.22);
    transform: translateX(2px);
  }

  .panel {
    background: #ffffff;
    border: 1px solid #e2e0ec;
    border-radius: 16px;
    overflow: hidden;
    box-shadow: 0 8px 24px -14px rgba(46, 53, 90, 0.12);
    animation: cardIn 0.36s ease 0.14s backwards;
  }

  .panel:last-of-type {
    animation-delay: 0.2s;
  }

  .group-label {
    margin: 0;
    padding: 0.75rem 1rem 0.5rem;
    font-family: "Plus Jakarta Sans", system-ui, sans-serif;
    font-size: 0.75rem;
    font-weight: 600;
    line-height: 1.2;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: #5a6278;
    border-bottom: 1px solid #efedf5;
  }

  .rows {
    display: flex;
    flex-direction: column;
  }

  .rows > :global(a + a) {
    border-top: 1px solid #efedf5;
  }

  @keyframes cardIn {
    from {
      opacity: 0;
      transform: translateY(10px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .footer {
    margin-top: auto;
    width: 100%;
    background-color: #2e355a;
    color: #d6d8e8;
    padding: 1.25rem 1.25rem calc(1.5rem + env(safe-area-inset-bottom, 0px));
    position: relative;
    z-index: 1;
  }

  .footer-inner {
    width: 100%;
    max-width: 28rem;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    text-align: center;
  }

  .footer-link {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 2.75rem;
    padding: 0 0.5rem;
    font-size: 0.875rem;
    color: #ffffff;
    text-decoration: none;
    border-radius: 6px;
    transition: opacity 0.15s ease;
  }

  .footer-link:hover,
  .footer-link:focus-visible {
    text-decoration: underline;
    text-underline-offset: 3px;
  }

  .footer-link:focus-visible {
    outline: 2px solid #ffffff;
    outline-offset: 2px;
  }

  .footer-divider {
    width: 100%;
    height: 1px;
    background-color: #495073;
  }

  .copyright {
    margin: 0.25rem 0 0;
    font-size: 0.78125rem;
    color: #d6d8e8;
  }

  @media (max-width: 420px) {
    .container {
      padding: 2.25rem 1rem 2.25rem;
    }

    .preview-well {
      height: 10.25rem;
    }

    .sleeve {
      width: 5.125rem;
    }
  }
</style>
