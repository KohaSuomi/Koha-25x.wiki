Bootstrap 5 -päivityksen myötä IntranetNav-järjestelmäasetuksen linkit eivät toimi oikein. Tässä on yksi toimiva esimerkki:

```
<li class="nav-link"><a href="https://siilinjarvenkirjasto.finna.fi" target="_finna" style="color:#FFFFFF">Siili-Finna</a></li>

<div class="dropdown">
  <button
    class="btn btn-dark dropdown-toggle"
    type="button"
    id="sivuDropdown"
    data-bs-toggle="dropdown"
    aria-expanded="false">
    Koha-Suomi
  </button>
  <ul class="dropdown-menu dropdown-menu-dark" aria-labelledby="sivuDropdown">
    <li><a class="dropdown-item" href="https://koha-suomi.fi/dokumentaatio/ohjeet/" target="_ohjeet">Ohjeet</a></li>
    <li><a class="dropdown-item" href="https://github.com/KohaSuomi/Koha/discussions" target="_tiedotteet">Tiedotteet</a></li>
    <li><a class="dropdown-item" href="https://koha-suomi.fi/muistiot" target="_muistiot">Muistiot</a></li>
    <li><a class="dropdown-item" href="https://github.com/orgs/KohaSuomi/projects/4" target="_tiketit">Tiketit</a></li>
    <li><hr class="dropdown-divider"></li>
    <li><a class="dropdown-item" href="https://www.youtube.com/@koha-suomi" target="_youtube">Koha-Suomen Youtube-kanava</a></li>
  </ul>
</div>
```
<img width="700" height="183" alt="kuva" src="https://github.com/user-attachments/assets/d51b4d29-baee-4751-bd91-4296ad360025" />

Linkit ovat siirtyneet navigointipalkissa vasemmallepäin.