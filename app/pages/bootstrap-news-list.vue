<template>
  <div>
    <main id="main-content" class="container py-4">
      <div class="p-5 mb-4 bg-light rounded-3">
        <h1 class="display-5 fw-bold">Aktuell</h1>
        <div class="row g-3">
          <div class="col-md-4">
            <label for="keyword" class="form-label">Stichwortfilter</label>
            <input type="text" class="form-control" id="keyword">
          </div>
          <div class="col-md-4">
            <label for="organisation" class="form-label">Organisation</label>
            <select id="organisation" class="form-select">
              <option selected>VBS - Alle</option>
            </select>
          </div>
          <div class="col-md-4">
            <label for="themen" class="form-label">Themen</label>
            <select id="themen" class="form-select">
              <option selected>- Alle -</option>
            </select>
          </div>
          <div class="col-md-3">
            <label for="date-start" class="form-label">Startdatum</label>
            <input type="date" class="form-control" id="date-start" value="2022-05-01">
          </div>
          <div class="col-md-3">
            <label for="date-end" class="form-label">Enddatum</label>
            <input type="date" class="form-control" id="date-end" value="2022-06-01">
          </div>
          <div class="col-md-3">
            <label for="content-type" class="form-label">Inhalts-Typ</label>
            <select id="content-type" class="form-select">
              <option selected>- Alle -</option>
              <option>Bericht</option>
            </select>
          </div>
        </div>
        <div class="mt-3">
          <span class="badge bg-primary">VBS - Alle <button type="button" class="btn-close btn-close-white" aria-label="Close"></button></span>
          <span class="badge bg-primary">Bericht <button type="button" class="btn-close btn-close-white" aria-label="Close"></button></span>
          <span class="badge bg-primary">01.05.2022 - 01.06.2022 <button type="button" class="btn-close btn-close-white" aria-label="Close"></button></span>
          <span class="badge bg-secondary">Filter zurücksetzen <button type="button" class="btn-close" aria-label="Close"></button></span>
        </div>
      </div>

      <div class="d-flex justify-content-between align-items-center mb-3">
        <div>
          <strong>127</strong> Suchergebnisse
          <a href="#" class="ms-3">Abo erstellen</a>
        </div>
        <div class="d-flex align-items-center">
          <select class="form-select form-select-sm me-2">
            <option selected>Sortieren</option>
            <option>nach Relevanz</option>
          </select>
          <div class="btn-group" role="group">
            <button type="button" class="btn btn-sm btn-outline-secondary">
              <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-list" viewBox="0 0 16 16">
                <path fill-rule="evenodd" d="M2.5 12a.5.5 0 0 1 .5-.5h10a.5.5 0 0 1 0 1H3a.5.5 0 0 1-.5-.5zm0-4a.5.5 0 0 1 .5-.5h10a.5.5 0 0 1 0 1H3a.5.5 0 0 1-.5-.5zm0-4a.5.5 0 0 1 .5-.5h10a.5.5 0 0 1 0 1H3a.5.5 0 0 1-.5-.5z"/>
              </svg>
            </button>
            <button type="button" class="btn btn-sm btn-outline-secondary">
              <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-grid" viewBox="0 0 16 16">
                <path d="M1 2.5A1.5 1.5 0 0 1 2.5 1h3A1.5 1.5 0 0 1 7 2.5v3A1.5 1.5 0 0 1 5.5 7h-3A1.5 1.5 0 0 1 1 5.5v-3zM2.5 2a.5.5 0 0 0-.5.5v3a.5.5 0 0 0 .5.5h3a.5.5 0 0 0 .5-.5v-3a.5.5 0 0 0-.5-.5h-3zM1 9.5A1.5 1.5 0 0 1 2.5 8h3A1.5 1.5 0 0 1 7 9.5v3A1.5 1.5 0 0 1 5.5 14h-3A1.5 1.5 0 0 1 1 12.5v-3zM2.5 9a.5.5 0 0 0-.5.5v3a.5.5 0 0 0 .5.5h3a.5.5 0 0 0 .5-.5v-3a.5.5 0 0 0-.5-.5h-3zm6.5-6.5A1.5 1.5 0 0 1 10.5 1h3A1.5 1.5 0 0 1 15 2.5v3A1.5 1.5 0 0 1 13.5 7h-3A1.5 1.5 0 0 1 9 5.5v-3zM10.5 2a.5.5 0 0 0-.5.5v3a.5.5 0 0 0 .5.5h3a.5.5 0 0 0 .5-.5v-3a.5.5 0 0 0-.5-.5h-3zm-1 7.5A1.5 1.5 0 0 1 10.5 8h3A1.5 1.5 0 0 1 15 9.5v3A1.5 1.5 0 0 1 13.5 14h-3A1.5 1.5 0 0 1 9 12.5v-3zM10.5 9a.5.5 0 0 0-.5.5v3a.5.5 0 0 0 .5.5h3a.5.5 0 0 0 .5-.5v-3a.5.5 0 0 0-.5-.5h-3z"/>
              </svg>
            </button>
          </div>
        </div>
      </div>

      <div class="row row-cols-1 row-cols-md-3 g-4">
        <div class="col">
          <div class="card h-100">
            <img src="https://picsum.photos/230/130/?image=29" class="card-img-top" alt="...">
            <div class="card-body">
              <h5 class="card-title">Search result one</h5>
              <p class="card-text">Max 150 chars, then truncate .Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa...</p>
            </div>
            <div class="card-footer">
              <small class="text-muted">12. May 2022</small>
            </div>
          </div>
        </div>
        <div class="col">
          <div class="card h-100">
            <img src="https://picsum.photos/130/230/?image=29" class="card-img-top" alt="...">
            <div class="card-body">
              <h5 class="card-title">Search result two</h5>
              <p class="card-text">Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et ma</p>
            </div>
            <div class="card-footer">
              <small class="text-muted">12. May 2022</small>
            </div>
          </div>
        </div>
        <div class="col">
          <div class="card h-100">
            <div class="card-body">
              <h5 class="card-title">Search result three</h5>
              <p class="card-text">Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et ma Lorem ipsum dolor sit amet, consectetuer adipiscing elit.</p>
            </div>
            <div class="card-footer">
              <small class="text-muted">12. May 2022</small>
            </div>
          </div>
        </div>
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
    </main>
  </div>
</template>

<script setup lang="ts">
// This page is a static demonstration of the Bootstrap theme for a news list page.
</script>
