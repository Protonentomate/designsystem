<template>
  <div>
    <main id="main-content" class="container py-4">
      <div class="p-5 mb-4 bg-light rounded-3">
        <h1 class="display-5 fw-bold">Reisen ins Ausland</h1>
        <div class="input-group mb-3">
          <input type="text" class="form-control" placeholder="Suchbegriff eingeben" aria-label="Suchbegriff eingeben">
          <button class="btn btn-outline-secondary" type="button">
            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-search" viewBox="0 0 16 16">
              <path d="M11.742 10.344a6.5 6.5 0 1 0-1.397 1.398h-.001c.03.04.062.078.098.115l3.85 3.85a1 1 0 0 0 1.415-1.414l-3.85-3.85a1.007 1.007 0 0 0-.115-.1zM12 6.5a5.5 5.5 0 1 1-11 0 5.5 5.5 0 0 1 11 0z"/>
            </svg>
          </button>
        </div>
        <div>
          <span class="badge rounded-pill bg-primary">all</span>
          <span class="badge rounded-pill bg-secondary">numeric</span>
          <span class="badge rounded-pill bg-secondary">a</span>
          <span class="badge rounded-pill bg-secondary">b</span>
          <span class="badge rounded-pill bg-secondary">c</span>
        </div>
      </div>

      <div class="d-flex justify-content-between align-items-center mb-3">
        <strong>1-15 von 22 Ländern</strong>
        <div class="btn-group">
          <button type="button" class="btn btn-outline-secondary dropdown-toggle" data-bs-toggle="dropdown" aria-expanded="false">
            Sortieren
          </button>
          <ul class="dropdown-menu">
            <li><a class="dropdown-item" href="#">Alphabetisch (A-Z)</a></li>
            <li><a class="dropdown-item" href="#">Alphabetisch (Z-A)</a></li>
          </ul>
        </div>
      </div>

      <div class="list-group">
        <a href="#" class="list-group-item list-group-item-action">
          <div class="d-flex w-100 justify-content-between">
            <h5 class="mb-1">Afganistan</h5>
            <small>10. August 2021</small>
          </div>
          <p class="mb-1">Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.</p>
          <small>PDF, 5.4 MB, 16. Oktober 2021</small>
        </a>
        <a href="#" class="list-group-item list-group-item-action">
          <div class="d-flex w-100 justify-content-between">
            <h5 class="mb-1">Australien</h5>
            <small>23. januar 2022</small>
          </div>
          <p class="mb-1">Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.</p>
          <small>PDF, 4.1 MB, 10. Oktober 2023</small>
        </a>
        <a href="#" class="list-group-item list-group-item-action">
          <div class="d-flex w-100 justify-content-between">
            <h5 class="mb-1">Brasilien</h5>
            <small>05. März 2020</small>
          </div>
          <p class="mb-1">Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.</p>
          <small>PDF, 3.9 MB, 08. April 2020</small>
        </a>
      </div>

      <div class="text-center mt-4">
        <button class="btn btn-outline-primary">Mehr laden</button>
      </div>
    </main>
  </div>
</template>

<script setup lang="ts">
// This page is a static demonstration of the Bootstrap theme for an index page.
// It uses the default Nuxt layout for the header and footer,
// and the content is built with Bootstrap 5 markup.
// The search, filter, and sort functionality is not implemented in this static version.
</script>
