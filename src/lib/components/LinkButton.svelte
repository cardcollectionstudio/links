<script lang="ts">
  type IconKind = "instagram" | "image";

  let {
    href,
    label,
    subtitle,
    iconSrc,
    iconKind = "image",
    iconTile = "neutral",
  } = $props<{
    href: string;
    label: string;
    subtitle?: string;
    iconSrc?: string;
    iconKind?: IconKind;
    iconTile?: "shopee" | "tokopedia" | "instagram" | "neutral";
  }>();
</script>

<a class="row" {href} target="_blank" rel="noopener noreferrer">
  <span class="icon-well icon-well--{iconTile}" aria-hidden="true">
    {#if iconKind === "instagram"}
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
        <rect width="20" height="20" x="2" y="2" rx="5" ry="5" />
        <circle cx="12" cy="12" r="4" />
        <circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none" />
      </svg>
    {:else if iconSrc}
      <img class="icon-img icon-img--{iconTile}" src={iconSrc} alt="" />
    {/if}
  </span>

  <span class="text">
    <span class="label">{label}</span>
    {#if subtitle}
      <span class="subtitle">{subtitle}</span>
    {/if}
  </span>

  <span class="arrow-chip" aria-hidden="true">
    <svg
      width="16"
      height="16"
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
    >
      <path d="M5 12h14" />
      <path d="m12 5 7 7-7 7" />
    </svg>
  </span>
</a>

<style>
  .row {
    display: flex;
    align-items: center;
    gap: 0.875rem;
    width: 100%;
    min-height: 4rem;
    padding: 0.8125rem 1rem;
    text-decoration: none;
    color: #262942;
    box-sizing: border-box;
    transition: background-color 0.18s ease;
  }

  .row:hover {
    background-color: #faf9fd;
  }

  .row:focus-visible {
    outline: 2px solid #2e355a;
    outline-offset: -2px;
  }

  .icon-well {
    flex-shrink: 0;
    width: 2.5rem;
    height: 2.5rem;
    border-radius: 10px;
    background-color: #f4f2f8;
    border: 1px solid #eceaf3;
    color: #2e355a;
    display: grid;
    place-items: center;
    overflow: hidden;
  }

  .icon-well--shopee {
    background-color: #ee4d2d;
    border: 0;
  }

  .icon-img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: contain;
  }

  .icon-img--shopee {
    width: 100%;
    height: 100%;
    border-radius: 0;
    object-fit: cover;
  }

  .icon-img--tokopedia {
    width: 1.75rem;
    height: 1.75rem;
    object-fit: contain;
  }

  .text {
    display: flex;
    flex-direction: column;
    min-width: 0;
    flex: 1;
    text-align: left;
    gap: 0.125rem;
  }

  .label {
    font-family: "Plus Jakarta Sans", system-ui, sans-serif;
    font-size: 0.96875rem;
    font-weight: 600;
    line-height: 1.25;
    letter-spacing: -0.01em;
    color: #262942;
  }

  .subtitle {
    font-family: "Plus Jakarta Sans", system-ui, sans-serif;
    font-size: 0.8125rem;
    font-weight: 400;
    line-height: 1.3;
    color: #5a6278;
  }

  .arrow-chip {
    flex-shrink: 0;
    width: 2rem;
    height: 2rem;
    border-radius: 8px;
    background-color: #f4f2f8;
    color: #2e355a;
    display: grid;
    place-items: center;
    transition:
      background-color 0.18s ease,
      color 0.18s ease,
      transform 0.18s ease;
  }

  .row:hover .arrow-chip,
  .row:focus-visible .arrow-chip {
    background-color: #2e355a;
    color: #ffffff;
    transform: translateX(2px);
  }
</style>
