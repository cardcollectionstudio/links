<header class="header">
  <img
    class="logo"
    src="/images/ccs-logo-indigo.svg"
    alt="Card Collection Studio"
    width="160"
    height="69"
  />
  <h1 class="heading">Custom TCG Sleeves</h1>
  <p class="tagline">Made to order from your art.</p>
</header>

<style>
  .header {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    margin-bottom: 1.5rem;
    width: 100%;
    animation: fadeIn 0.35s ease backwards;
  }

  .logo {
    width: 9.75rem;
    height: auto;
    display: block;
    margin-bottom: 1rem;
  }

  .heading {
    margin: 0;
    font-family: "Plus Jakarta Sans", system-ui, sans-serif;
    font-size: clamp(1.75rem, 6vw, 2.125rem);
    font-weight: 700;
    line-height: 1.1;
    letter-spacing: -0.025em;
    color: #262942;
    text-wrap: balance;
  }

  .tagline {
    margin: 0.5rem 0 0;
    font-size: 0.9375rem;
    font-weight: 400;
    line-height: 1.5;
    color: #4e556b;
  }

  @keyframes fadeIn {
    from {
      opacity: 0;
      transform: translateY(6px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
</style>
