<script>
  export let name;

  let alerts = [
    { id: 1, line: "Line 1", type: "delay", message: "Delays of 10-15 minutes due to signal problems" },
    { id: 2, line: "Line 2", type: "closure", message: "Station closure at Bloor-Yonge until 6 PM" },
    { id: 3, line: "Line 3", type: "info", message: "Regular service operating" }
  ];

  let lastUpdated = new Date();
  let filterType = "all";

  function refreshAlerts() {
    lastUpdated = new Date();
  }

  $: filteredAlerts = filterType === "all"
    ? alerts
    : alerts.filter(alert => alert.type === filterType);

  function getTypeLabel(type) {
    const labels = {
      delay: "Delay",
      closure: "Closure",
      info: "Info"
    };
    return labels[type] || type;
  }
</script>

<style>
  .alerts-container {
    padding: 20px;
    max-width: 600px;
    margin: 0 auto;
  }

  .header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
    flex-wrap: wrap;
    gap: 10px;
  }

  h2 {
    color: #003366;
    margin: 0;
    font-size: 1.5rem;
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .badge {
    background: #003366;
    color: white;
    padding: 4px 10px;
    border-radius: 12px;
    font-size: 0.85rem;
    font-weight: normal;
  }

  .header-controls {
    display: flex;
    gap: 10px;
    align-items: center;
    flex-wrap: wrap;
  }

  .refresh-btn {
    background: #003366;
    color: white;
    border: none;
    padding: 8px 16px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 0.9rem;
    transition: background 0.2s;
  }

  .refresh-btn:hover {
    background: #004488;
  }

  .refresh-btn:active {
    transform: scale(0.98);
  }

  .last-updated {
    font-size: 0.85rem;
    color: #666;
  }

  .filters {
    display: flex;
    gap: 8px;
    margin-bottom: 20px;
    flex-wrap: wrap;
  }

  .filter-btn {
    background: white;
    border: 1px solid #ddd;
    padding: 6px 12px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 0.9rem;
    transition: all 0.2s;
  }

  .filter-btn:hover {
    background: #f5f5f5;
  }

  .filter-btn.active {
    background: #003366;
    color: white;
    border-color: #003366;
  }

  .alert-item {
    background: #f5f5f5;
    border-left: 4px solid #003366;
    padding: 15px;
    margin-bottom: 12px;
    border-radius: 4px;
  }

  .alert-item.delay {
    border-left-color: #ff6b35;
  }

  .alert-item.closure {
    border-left-color: #d32f2f;
  }

  .alert-item.info {
    border-left-color: #2196f3;
  }

  .alert-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 8px;
    flex-wrap: wrap;
    gap: 8px;
  }

  .alert-line {
    font-weight: bold;
    color: #003366;
    font-size: 1.1rem;
  }

  .alert-type-badge {
    padding: 4px 10px;
    border-radius: 12px;
    font-size: 0.75rem;
    font-weight: 600;
    text-transform: uppercase;
  }

  .alert-type-badge.delay {
    background: #ff6b35;
    color: white;
  }

  .alert-type-badge.closure {
    background: #d32f2f;
    color: white;
  }

  .alert-type-badge.info {
    background: #2196f3;
    color: white;
  }

  .alert-message {
    color: #333;
    line-height: 1.5;
  }

  .no-alerts {
    text-align: center;
    color: #666;
    padding: 20px;
  }
</style>

<div class="alerts-container">
  <div class="header">
    <h2>
      Service Alerts
      <span class="badge">{filteredAlerts.length}</span>
    </h2>
    <div class="header-controls">
      <button class="refresh-btn" on:click={refreshAlerts}>Refresh</button>
    </div>
  </div>

  <div class="last-updated">
    Last updated: {lastUpdated.toLocaleTimeString()}
  </div>

  <div class="filters">
    <button
      class="filter-btn"
      class:active={filterType === "all"}
      on:click={() => filterType = "all"}
    >
      All
    </button>
    <button
      class="filter-btn"
      class:active={filterType === "delay"}
      on:click={() => filterType = "delay"}
    >
      Delays
    </button>
    <button
      class="filter-btn"
      class:active={filterType === "closure"}
      on:click={() => filterType = "closure"}
    >
      Closures
    </button>
    <button
      class="filter-btn"
      class:active={filterType === "info"}
      on:click={() => filterType = "info"}
    >
      Info
    </button>
  </div>

  {#if filteredAlerts.length > 0}
    {#each filteredAlerts as alert (alert.id)}
      <div class="alert-item {alert.type}">
        <div class="alert-header">
          <div class="alert-line">{alert.line}</div>
          <span class="alert-type-badge {alert.type}">{getTypeLabel(alert.type)}</span>
        </div>
        <div class="alert-message">{alert.message}</div>
      </div>
    {/each}
  {:else}
    <div class="no-alerts">No alerts found</div>
  {/if}
</div>
