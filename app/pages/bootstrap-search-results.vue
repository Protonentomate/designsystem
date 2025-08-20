<template>
  <div>
    <main id="main-content" class="container py-4">
      <div class="p-5 mb-4 bg-light rounded-3">
        <h1 class="display-5 fw-bold">Search Results</h1>
        <div class="input-group mb-3">
          <input type="text" class="form-control" placeholder="Search" value="Search entry here">
          <button class="btn btn-outline-secondary" type="button">
            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-search" viewBox="0 0 16 16">
              <path d="M11.742 10.344a6.5 6.5 0 1 0-1.397 1.398h-.001c.03.04.062.078.098.115l3.85 3.85a1 1 0 0 0 1.415-1.414l-3.85-3.85a1.007 1.007 0 0 0-.115-.1zM12 6.5a5.5 5.5 0 1 1-11 0 5.5 5.5 0 0 1 11 0z"/>
            </svg>
          </button>
        </div>
      </div>

      <ul class="nav nav-tabs" id="myTab" role="tablist">
        <li class="nav-item" role="presentation">
          <button class="nav-link active" id="webseiten-tab" data-bs-toggle="tab" data-bs-target="#webseiten" type="button" role="tab" aria-controls="webseiten" aria-selected="true">Webseiten</button>
        </li>
        <li class="nav-item" role="presentation">
          <button class="nav-link" id="dokumente-tab" data-bs-toggle="tab" data-bs-target="#dokumente" type="button" role="tab" aria-controls="dokumente" aria-selected="false">Dokumente und Dateien</button>
        </li>
      </ul>
      <div class="tab-content" id="myTabContent">
        <div class="tab-pane fade show active" id="webseiten" role="tabpanel" aria-labelledby="webseiten-tab">
          <div class="d-flex justify-content-between align-items-center my-3">
            <div><strong>127</strong> Suchergebnisse</div>
            <div>
              Sortierung nach:
              <div class="form-check form-check-inline">
                <input class="form-check-input" type="radio" name="sortOptions" id="relevanz" value="relevance" checked>
                <label class="form-check-label" for="relevanz">Relevanz</label>
              </div>
              <div class="form-check form-check-inline">
                <input class="form-check-input" type="radio" name="sortOptions" id="datum" value="date">
                <label class="form-check-label" for="datum">Datum</label>
              </div>
            </div>
          </div>

          <div class="list-group">
            <a href="#" class="list-group-item list-group-item-action">
              <div class="d-flex w-100 justify-content-between">
                <h5 class="mb-1">Search result one</h5>
                <small>12. April 2022</small>
              </div>
              <p class="mb-1">Max 150 chars, then truncate .Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa...</p>
              <small>Article</small>
            </a>
            <a href="#" class="list-group-item list-group-item-action">
              <div class="d-flex w-100 justify-content-between">
                <h5 class="mb-1">Search result two</h5>
                <small>12. April 2022</small>
              </div>
              <p class="mb-1">Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et ma</p>
              <small>Blogpost</small>
            </a>
          </div>

          <nav aria-label="Page navigation example" class="mt-4 d-flex justify-content-end">
            <ul class="pagination">
              <li class="page-item"><a class="page-link" href="#">Previous</a></li>
              <li class="page-item"><a class="page-link" href="#">1</a></li>
              <li class="page-item"><a class="page-link" href="#">2</a></li>
              <li class="page-item"><a class="page-link" href="#">3</a></li>
              <li class="page-item"><a class="page-link" href="#">Next</a></li>
            </ul>
          </nav>

          <div class="alert alert-info mt-4" role="alert">
            <h4 class="alert-heading">Haben Sie nicht gefunden wonach Sie suchen?</h4>
            <p>Gerne geben wir Ihnen auch persönlich Auskunft. Bitte melden Sie sich via Kontaktformular bei uns.</p>
            <hr>
            <a href="#" class="alert-link">Kontaktformular</a>
          </div>
        </div>
        <div class="tab-pane fade" id="dokumente" role="tabpanel" aria-labelledby="dokumente-tab">
          <p class="p-3">Suchergebnisse für Dokumente und Dateien</p>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup lang="ts">
// This page is a static demonstration of the Bootstrap theme for a search results page.
</script>
