# Filogenetyczna analiza konserwatywności białka RB1

Projekt bada, jak zachowane ewolucyjnie jest białko retinoblastoma (pRB, kodowane przez **RB1**) u kręgowców. Analizujemy sekwencje ortologów, ich relacje filogenetyczne oraz wybrane różnice między gatunkami. Dodatkowo porównujemy drzewa dla białka **E2F**, partnera RB1 w regulacji przejścia komórki z fazy G1 do S.

> Projekt powstał w ramach analizy filogenetycznej. Wyniki porównań sekwencji i przewidywanych struktur mają charakter bioinformatyczny i same w sobie nie stanowią dowodu funkcjonalnego ani klinicznego.

## Pytania badawcze

- Które regiony i pozycje aminokwasowe RB1 są najbardziej zachowane u kręgowców?
- Jak zmienia się podobieństwo sekwencji między blisko i daleko spokrewnionymi grupami?
- Czy drzewa RB1 i E2F odzwierciedlają podobne relacje ewolucyjne?
- Czy wybór modelu substytucji wpływa na odtworzone drzewo?
- Jak podobieństwo sekwencji przekłada się na podobieństwo przewidywanych struktur RB1?

## Dane i zakres

Sekwencje ortologów pobrano z NCBI, używając ludzkiego genu **RB1 (NM_000321.3)** jako punktu odniesienia. Z puli dostępnych kręgowców wybrano wszystkie dostępne sekwencje naczelnych oraz reprezentatywne gatunki pozostałych grup. Po wyborze kanonicznej, najdłuższej izoformy wykorzystano **73 sekwencje białka RB1**; analizę uzupełniono o ortologi **E2F** tam, gdzie były dostępne. Szczegóły doboru próby i ograniczenia anotacji opisuje notebook.

## Przebieg analizy

1. **Pobranie i przygotowanie danych** – zebranie metadanych ortologów z NCBI, dołączenie informacji taksonomicznej, wybór reprezentatywnych organizmów i filtrowanie izoform.
2. **Wyrównanie sekwencji** – przygotowanie wielokrotnych wyrównań białek RB1 i E2F w MAFFT. Dla szerokiego zakresu kręgowców zastosowano strategię E-INS-i i macierz BLOSUM45; dla wybranych porównań ssaków użyto również BLOSUM80.
3. **Rekonstrukcja drzew** – wykorzystanie IQ-TREE z automatycznym wyborem modelu (MFP), oceną wsparcia UFBoot i SH-aLRT. Porównano również rekonstrukcje RB1 z modelami Q.MAMMAL+G4 i Q.PFAM+G4.
4. **Ocena konserwatywności** – przegląd wyrównania RB1 w Jalview oraz porównania identyczności i occupancy, w tym osobno wśród naczelnych i płazów.
5. **Porównanie struktur** – w raporcie zestawiono wybrane przewidywane struktury RB1 z AlphaFoldDB przy użyciu PyMOL.

## Najważniejsze obserwacje

- RB1 jest bardzo podobne sekwencyjnie wśród analizowanych naczelnych: średnia identyczność wyniosła **98,56%**, a **83,09%** kolumn zawierających aminokwas było identycznych.
- Dla szerszej próby kręgowców zachowane pozycje występują nierównomiernie w sekwencji; zmienność zależy od porównywanych grup.
- Drzewa uzyskane dla RB1 i E2F zachowują zbliżony ogólny obraz relacji w głównych grupach, choć niektóre szczegółowe rozgałęzienia różnią się lub mają słabe wsparcie.
- Porównanie modeli Q.MAMMAL+G4 i Q.PFAM+G4 zachowało **60 z 70** porównywanych kladów wewnętrznych; część relacji zależy od modelu.
- W dwóch przykładowych porównaniach struktur RB1 raport podaje RMSD **0,925** dla pary naczelnych oraz **0,690** dla pary ryb. Są to wyniki dla wybranych struktur przewidywanych, a nie pełny test wszystkich ortologów.

Szczegółowe metody, wykresy i interpretację wyników zawiera raport projektu oraz notebook `kod.ipynb`.

## Struktura repozytorium

```text
.
├── kod.ipynb
├── dane/
│   ├── metadata.zip
│   ├── orthologs.tsv
│   ├── orthologs_with_taxonomy.tsv
│   ├── selected_gene_ids.txt
│   └── selected_proteins.faa
└── wyniki/
    ├── alignmenty/
    │   ├── RB1_alignment.fasta
    │   ├── RB1_correctednames.fasta
    │   └── aligned_*.faa
    ├── drzewa/
    │   ├── pliki drzew i raportów IQ-TREE
    │   └── wykresy PNG/PDF dla różnych rekonstrukcji
    └── eins_trees/
        └── wykresy drzew RB1 i E2F, także z bootstrapem i adnotacjami domen
```

### Rola najważniejszych plików i katalogów

- **`kod.ipynb`** – główny notatnik projektu. Zawiera pobieranie i selekcję danych, przygotowanie sekwencji, polecenia MAFFT i IQ-TREE oraz kod do rysowania drzew.
- **`dane/metadata.zip`** – pakiet metadanych pobrany z NCBI.
- **`dane/orthologs.tsv`** – zestawienie ortologów z NCBI.
- **`dane/orthologs_with_taxonomy.tsv`** – zestawienie ortologów rozszerzone o klasyfikację taksonomiczną, wykorzystywane przy doborze gatunków i kolorowaniu drzew.
- **`dane/selected_gene_ids.txt`** – identyfikatory genów wybranych do dalszej analizy.
- **`dane/selected_proteins.faa`** – wybrane sekwencje białkowe w formacie FASTA.
- **`wyniki/alignmenty/`** – wyrównania sekwencji RB1 i E2F. Pliki `.faa` i `.fasta` zawierają sekwencje wyrównane; warianty z poprawionymi lub uproszczonymi nazwami ułatwiają dalszą analizę i prezentację.
- **`wyniki/drzewa/`** – pliki drzew w formatach Newick/IQ-TREE oraz ich wizualizacje i raporty. Znajdują się tu m.in. porównania metod NJ/UPGMA i modeli substytucji.
- **`wyniki/eins_trees/`** – wizualizacje drzew RB1 i E2F z analizy MAFFT E-INS-i; część wersji pokazuje wartości wsparcia bootstrap, a drzewa RB1 są też kolorowane według adnotacji domen.

Rozszerzenia wyników: **`.faa`/`.fasta`** – sekwencje, **`.treefile`/`.dnd`** – drzewa, **`.iqtree`** – raport analizy IQ-TREE, **`.png`/`.pdf`** – grafiki drzew.

## Odtwarzanie analizy

Otwórz `kod.ipynb` w Jupyter Notebook lub JupyterLab i wykonuj komórki zgodnie z kolejnością notebooka. Do pełnego przebiegu potrzebne są:

- Python oraz biblioteki wykorzystywane przez notebook, m.in. Biopython, pandas i matplotlib;
- narzędzia **NCBI Datasets CLI** (`datasets`, `dataformat`), ponieważ notebook pobiera dane z NCBI;
- **MAFFT** do wyrównywania sekwencji;
- **IQ-TREE** do rekonstrukcji drzew.

Przykładowe polecenia wyrównania użyte w notebooku:

```bash
mafft --genafpair --maxiterate 1000 --bl 45 dane/selected_proteins.faa \
  > wyniki/alignmenty/aligned_selected_proteins.faa
```

```bash
mafft --genafpair --maxiterate 1000 --bl 45 dane/selected_proteins_e2f.faa \
  > wyniki/alignmenty/aligned_selected_proteins_e2f.faa
```

Przykładowa rekonstrukcja drzewa w IQ-TREE (analogiczne polecenie wykonuje notebook):

```bash
iqtree -s wyniki/alignmenty/aligned_selected_proteins_simple_name.faa \
  -m MFP -B 1000 -alrt 1000 -T AUTO --prefix wyniki/eins_trees/rb1
```

Pobieranie danych wymaga połączenia z internetem. Notebook tworzy również pliki pośrednie, które nie wszystkie są przechowywane w repozytorium, dlatego może być konieczne ponowne pobranie danych i przygotowanie wejściowych sekwencji przed uruchomieniem dalszych komórek. W zależności od katalogu roboczego może być też potrzebne utworzenie katalogów wyjściowych wskazanych w notebooku.

## Źródła danych

- [NCBI Gene](https://www.ncbi.nlm.nih.gov/gene/) – ortologi i sekwencje.
- [MAFFT](https://mafft.cbrc.jp/alignment/server/) – wyrównywanie sekwencji.
- [IQ-TREE](http://www.iqtree.org/) – rekonstrukcja filogenetyczna.
- [NCBI Conserved Domain Database (CDD)](https://www.ncbi.nlm.nih.gov/Structure/cdd/wrpsb.cgi) – adnotacje domen wykorzystane do kolorowania drzew.
- [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk/) – przewidywane struktury wykorzystane w porównaniach opisanych w raporcie.

## Autorzy

**Karina Dal i Maria Wilusz**
