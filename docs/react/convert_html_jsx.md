

# Kod Html do zamiany na komponenty React-a (JSX)

### Przykład 1: Lista recenzji filmu (ReviewList + ReviewItem)

```html
<section class="container my-4">
  <h3 class="mb-3">Recenzje widzów</h3>
  <ul class="list-group shadow-sm">
    
    <li class="list-group-item p-3">
      <div class="d-flex justify-content-between align-items-center">
        <h6 class="mb-0 fw-bold">Anna Kowalska</h6>
        <span class="badge bg-warning text-dark">9/10</span>
      </div>
      <small class="text-muted">Dodano: 12.10.2025</small>
      <hr class="my-2">
      <p class="mb-0">Świetny scenariusz i niesamowita muzyka. Trzyma w napięciu do samego końca.</p>
    </li>

    <li class="list-group-item p-3">
      <div class="d-flex justify-content-between align-items-center">
        <h6 class="mb-0 fw-bold">Marek Nowak</h6>
        <span class="badge bg-warning text-dark">7/10</span>
      </div>
      <small class="text-muted">Dodano: 15.10.2025</small>
      <hr class="my-2">
      <p class="mb-0">Dobry film, ale momentami zbyt skomplikowany. Warto obejrzeć drugi raz.</p>
    </li>

    <li class="list-group-item p-3">
      <div class="d-flex justify-content-between align-items-center">
        <h6 class="mb-0 fw-bold">Katarzyna Wiśniewska</h6>
        <span class="badge bg-warning text-dark">10/10</span>
      </div>
      <small class="text-muted">Dodano: 20.10.2025</small>
      <hr class="my-2">
      <p class="mb-0">Arcydzieło kina sci-fi. Absolutny klasyk!</p>
    </li>

  </ul>
</section>
```

### Przykład 2: Cennik biletów do kina (PricingSection + TicketCard)

```html
<div class="container my-5">
  <h2 class="text-center mb-4">Cennik biletów</h2>
  <div class="row g-4">

    <div class="col-md-4">
      <div class="card text-center h-100 border-secondary">
        <div class="card-header bg-secondary text-white fw-bold">Bilet Ulgowy</div>
        <div class="card-body">
          <h3 class="card-title" style="font-size: 2.5rem;">18 zł</h3>
          <p class="card-text text-muted">Dla uczniów, studentów i seniorów za okazaniem legitymacji.</p>
          <button type="button" class="btn btn-outline-secondary w-100">Wybierz ulgowy</button>
        </div>
      </div>
    </div>

    <div class="col-md-4">
      <div class="card text-center h-100 border-primary">
        <div class="card-header bg-primary text-white fw-bold">Bilet Normalny</div>
        <div class="card-body">
          <h3 class="card-title" style="font-size: 2.5rem;">26 zł</h3>
          <p class="card-text text-muted">Standardowy bilet na wszystkie seanse 2D w tygodniu i weekendy.</p>
          <button type="button" class="btn btn-primary w-100">Wybierz normalny</button>
        </div>
      </div>
    </div>

    <div class="col-md-4">
      <div class="card text-center h-100 border-dark">
        <div class="card-header bg-dark text-white fw-bold">Bilet VIP</div>
        <div class="card-body">
          <h3 class="card-title" style="font-size: 2.5rem;">45 zł</h3>
          <p class="card-text text-muted">Wygodne fotele rozkładane w strefie VIP oraz duży popcorn w cenie.</p>
          <button type="button" class="btn btn-dark w-100">Wybierz VIP</button>
        </div>
      </div>
    </div>

  </div>
</div>
```