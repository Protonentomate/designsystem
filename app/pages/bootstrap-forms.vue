<template>
  <div>
    <main id="main-content" class="container py-4">
      <div class="p-5 mb-4 bg-light rounded-3">
        <h1 class="display-5 fw-bold">Form Example</h1>
      </div>

      <div class="row">
        <div class="col-md-8 offset-md-2">
          <h2>Classical input types</h2>
          <form class="form">
            <div class="mb-3">
              <label for="text-id-0" class="form-label">Input type text</label>
              <input type="text" class="form-control" id="text-id-0" placeholder="Placeholder">
            </div>
            <div class="mb-3">
              <label for="select" class="form-label">Select</label>
              <select class="form-select" id="select">
                <option disabled selected>Choose your country</option>
                <option>Switzerland</option>
                <option>Swaziland</option>
                <option>Sweden</option>
              </select>
            </div>
            <div class="mb-3">
              <div class="form-check">
                <input class="form-check-input" type="radio" name="radio-group-1" id="radio-0" value="value-0">
                <label class="form-check-label" for="radio-0">Label for value one</label>
              </div>
              <div class="form-check">
                <input class="form-check-input" type="radio" name="radio-group-1" id="radio-1" value="value-1">
                <label class="form-check-label" for="radio-1">Label for value two</label>
              </div>
              <div class="form-check">
                <input class="form-check-input" type="radio" name="radio-group-1" id="radio-2" value="value-2">
                <label class="form-check-label" for="radio-2">Label for value three</label>
              </div>
            </div>
            <div class="mb-3">
              <div class="form-check">
                <input class="form-check-input" type="checkbox" name="checkbox-group-1" id="checkbox-0" value="value-0">
                <label class="form-check-label" for="checkbox-0">Label for value one</label>
              </div>
              <div class="form-check">
                <input class="form-check-input" type="checkbox" name="checkbox-group-1" id="checkbox-1" value="value-1">
                <label class="form-check-label" for="checkbox-1">Label for value two</label>
              </div>
            </div>
          </form>

          <h2 class="mt-5">Other input types</h2>
          <form class="form">
            <div class="mb-3">
              <label for="color-id" class="form-label">Input type color</label>
              <input type="color" class="form-control form-control-color" id="color-id" value="#e53940" title="Choose your color">
            </div>
            <div class="mb-3">
              <label for="date-id" class="form-label">Input type date</label>
              <input type="date" class="form-control" id="date-id">
            </div>
            <div class="mb-3">
              <label for="datetime-local-id" class="form-label">Input type datetime-local</label>
              <input type="datetime-local" class="form-control" id="datetime-local-id">
            </div>
            <div class="mb-3">
              <label for="email-id" class="form-label">Input type email</label>
              <input type="email" class="form-control" id="email-id" placeholder="Placeholder">
            </div>
            <div class="mb-3">
              <label for="file-id" class="form-label">Input type file</label>
              <input type="file" class="form-control" id="file-id">
            </div>
            <div class="mb-3">
              <label for="month-id" class="form-label">Input type month</label>
              <input type="month" class="form-control" id="month-id">
            </div>
            <div class="mb-3">
              <label for="number-id" class="form-label">Input type number</label>
              <input type="number" class="form-control" id="number-id" placeholder="Placeholder">
            </div>
            <div class="mb-3">
                <label for="number-id2" class="form-label">Input type number with restrictions</label>
                <input type="number" class="form-control" id="number-id2" value="10" min="0" max="100" step="10">
            </div>
            <div class="mb-3">
              <label for="password-id" class="form-label">Input type password</label>
              <input type="password" class="form-control" id="password-id" placeholder="Placeholder">
            </div>
            <div class="mb-3">
              <label for="range-id" class="form-label">Input type range</label>
              <input type="range" class="form-range" id="range-id" min="0" max="50">
            </div>
            <div class="mb-3">
                <label for="search-id" class="form-label">Input type search</label>
                <input type="search" class="form-control" id="search-id" placeholder="Placeholder">
            </div>
            <div class="mb-3">
                <label for="tel-id" class="form-label">Input type tel</label>
                <input type="tel" class="form-control" id="tel-id" placeholder="Placeholder" pattern="[0-9]{3}-[0-9]{2}-[0-9]{3}">
            </div>
            <div class="mb-3">
                <label for="time-id" class="form-label">Input type time</label>
                <input type="time" class="form-control" id="time-id" placeholder="Placeholder">
            </div>
            <div class="mb-3">
                <label for="url-id" class="form-label">Input type url</label>
                <input type="url" class="form-control" id="url-id" placeholder="Placeholder">
            </div>
            <div class="mb-3">
                <label for="week-id" class="form-label">Input type week</label>
                <input type="week" class="form-control" id="week-id" placeholder="Placeholder">
            </div>
          </form>

          <h2 class="mt-5">Required fields example</h2>
          <form class="form">
            <div class="mb-3">
              <label for="text-id-required" class="form-label">Input type text</label>
              <input type="text" class="form-control" id="text-id-required" placeholder="Placeholder" required>
            </div>
            <div class="mb-3">
              <label for="select-required" class="form-label">Select</label>
              <select class="form-select" id="select-required" required>
                <option disabled selected value="">Choose your country</option>
                <option>Switzerland</option>
                <option>Swaziland</option>
                <option>Sweden</option>
              </select>
            </div>
          </form>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup lang="ts">
// This page is a static demonstration of the Bootstrap theme for form elements.
</script>
