# Projekat I – Marko Kostić (1754)

**Predmet:** Mašinsko učenje
**Tema:** Predviđanje vrste prevoza kojom stanovnici Hanoja obavljaju svakodnevna putovanja (klasifikacija u više klasa)
**Ciljna promenljiva:** `vehic`, svedena na tri klase: `moto`, `car` i `other` (sve ostale vrste prevoza)
**Skup podataka:** [Vehicle at Ha Noi](https://www.kaggle.com/datasets/thanhlamdev/vehicle-at-ha-noi) – anketa projekta UTM-Hanoi (Urban Transport Modelling for Sustainable Well-Being in Hanoi), ~25.600 ispitanika, 58 kolona. Licenca: Apache 2.0.

## Pokretanje

1. Python 3.11–3.13. Instalacija biblioteka:

   ```powershell
   pip install -r requirements.txt
   ```

2. Podaci su deo repozitorijuma (`data/`), pa nije potrebno posebno preuzimanje. Ako fajlovi nedostaju, notebook ih sam preuzima sa Kaggle-a (paket `kagglehub`, nalog nije potreban).

3. Pokrenuti notebook od početka do kraja:

   ```powershell
   jupyter nbconvert --to notebook --execute --inplace projekat.ipynb
   ```

   ili u Jupyter-u: *Kernel → Restart & Run All*.

**Ponovljivost:** svi slučajni postupci koriste `RANDOM_STATE = 42` (podela, unakrsna validacija, modeli, bootstrap). Verzije biblioteka ispisuju se u prvoj ćeliji notebook-a.

## Struktura repozitorijuma

| Putanja | Sadržaj |
|---|---|
| `projekat.ipynb` | ceo projekat: 8 zadataka, kod, tabele rezultata, diskusija |
| `data/` | podaci sa Kaggle-a, neizmenjeni: `dataHN.csv` (anketa) i `district_data.csv` (okruzi, ne koristi se); autor objave *thanhlamdev*, licenca Apache 2.0 |
| `requirements.txt` | potrebne biblioteke |

## Kontrolna lista za predaju

- [ ] 1. Definisanje problema: izvor, jedan primer, ciljna promenljiva, atributi dostupni u trenutku predviđanja, provera kolona koje otkrivaju ishod
- [ ] 2. Test skup izdvojen na početku, način podele obrazložen
- [ ] 3. EDA na trening skupu; svaki postupak pripreme obrazložen nalazom; provera curenja podataka
- [ ] 4. Glavna metrika obrazložena; baseline, ≥2 pojedinačna modela, boosting, stacking
- [ ] 5. Iste validacione podele i metrika; rezultati pre/posle podešavanja; sve što uči iz podataka u `Pipeline`; stacking na out-of-fold predikcijama
- [ ] 6. Redukcija dimenzionalnosti u `Pipeline`; sa i bez redukcije; broj atributa pre/posle; zaključak
- [ ] 7. Dva modela izabrana pre test skupa; rezultat oba, razlika i 95% interval poverenja
- [ ] 8. Interpretacija, matrica konfuzije, analiza grešaka, diskusija (praktični značaj, složenost, ograničenja)
- [ ] Sve ćelije izvršene redom, izlazi sačuvani
- [ ] Javni GitHub repozitorijum, link postavljen na forum predmeta
