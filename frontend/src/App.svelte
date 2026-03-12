<script lang="ts">
  // State for the journal entry
  let entryDate = new Date().toISOString().split('T')[0];
  let entryText = '';
  
  // State for microdose tracking
  let doseAmount = '';
  let doseStrain = '';
  let doseNotes = '';

  function saveEntry() {
    console.log("Saving entry:", { entryDate, entryText, doseAmount, doseStrain, doseNotes });
    // In a real app, this would send data to the backend
    alert("Entry saved!");
  }
</script>

<main class="journal-container">
  <div class="journal-cover">
    <div class="journal-pages">
      <!-- Left Page: Microdose Tracker -->
      <div class="page left-page">
        <h2>🍄 Microdose Tracker</h2>
        <div class="form-group">
          <label for="date">Date</label>
          <input type="date" id="date" bind:value={entryDate} />
        </div>
        
        <div class="form-group">
          <label for="strain">Strain</label>
          <input type="text" id="strain" placeholder="e.g., Golden Teacher" bind:value={doseStrain} />
        </div>

        <div class="form-group">
          <label for="amount">Amount (g)</label>
          <input type="number" step="0.01" id="amount" placeholder="0.1" bind:value={doseAmount} />
        </div>

        <div class="form-group">
          <label for="dose-notes">Effects / Notes</label>
          <textarea id="dose-notes" rows="6" placeholder="How are you feeling?" bind:value={doseNotes}></textarea>
        </div>
      </div>

      <!-- Right Page: Journal Entry -->
      <div class="page right-page">
        <h2>🖋️ Daily Journal</h2>
        <div class="form-group full-height">
          <textarea class="journal-text" placeholder="Dear journal..." bind:value={entryText}></textarea>
        </div>
        <div class="actions">
          <button class="save-btn" on:click={saveEntry}>Save Entry</button>
        </div>
      </div>
    </div>
  </div>
</main>
