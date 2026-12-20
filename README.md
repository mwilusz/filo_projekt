# Konserwatywność białka RB1 u kręgowców

Projekt poświęcony jest analizie ewolucyjnej białka RB1 u kręgowców. Sprawdzono, które jego fragmenty są zachowane między gatunkami, jak układają się ich relacje filogenetyczne oraz czy podobny obraz otrzymujemy dla białka E2F, współpracującego z RB1 w regulacji cyklu komórkowego.

Analiza obejmuje dane o ortologach, wyrównania sekwencji, drzewa filogenetyczne, ocenę konserwatywności aminokwasów oraz porównanie wybranych struktur białka.

## Przebieg analizy

### 1. Zebranie danych o ortologach RB1

Punktem wyjścia była sekwencja ludzkiego genu **RB1** (NM_000321.3). Dane o ortologach pobrano z NCBI. Spośród dostępnych kręgowców wybrano wszystkie dostępne sekwencje naczelnych oraz reprezentatywne gatunki pozostałych grup.

Metadane i zestawienia ortologów znajdują się w katalogu **`dane/`**:

- `metadata.zip` – pobrany pakiet metadanych NCBI;
- `orthologs.tsv` – podstawowe zestawienie ortologów;
- `orthologs_with_taxonomy.tsv` – zestawienie uzupełnione o informacje taksonomiczne;
- `selected_gene_ids.txt` – identyfikatory genów wybranych do dalszej analizy.

### 2. Wybór sekwencji białkowych

Jeśli dla organizmu dostępnych było kilka izoform, do porównania wybierano najdłuższą. W ten sposób przygotowano zbiór **73 sekwencji białka RB1**. Sekwencje zapisano w formacie FASTA.

Wybrane białka znajdują się w pliku **`dane/selected_proteins.faa`**. Kroki pobierania danych, selekcji organizmów i filtrowania izoform opisuje notebook **`kod.ipynb`**.

### 3. Wstępne drzewa i porównanie z E2F

Na podstawie wybranych sekwencji przygotowano wstępne drzewa filogenetyczne RB1. W repozytorium znajdują się drzewa w formatach Newick oraz ich wizualizacje, m.in. drzewa NJ i UPGMA.

Następnie zebrano dane o ortologach **E2F**, aby porównać relacje ewolucyjne tego białka z relacjami dla RB1. Nie wszystkie gatunki miały dostępny anotowany ortolog E2F, dlatego zbiory dla obu białek nie są identyczne.

Pliki wstępnych drzew i ich wizualizacje znajdują się w **`wyniki/drzewa/`**. Przygotowanie danych i opis porównania RB1 z E2F są w **`kod.ipynb`**.

### 4. Wyrównanie sekwencji

Sekwencje RB1 i E2F wyrównano programem MAFFT. Wyrównanie pozwala zestawić odpowiadające sobie pozycje białek oraz uwzględnić podstawienia aminokwasów i luki. Dla analizy kręgowców zastosowano strategię E-INS-i i macierz BLOSUM45; dla wybranych porównań ssaków wykorzystano również BLOSUM80.

Wyrównania znajdują się w katalogu **`wyniki/alignmenty/`**. Są tam pliki RB1 i E2F, a także warianty z poprawionymi lub uproszczonymi nazwami sekwencji, przygotowane do dalszej analizy. Przykładowo:

- `aligned_selected_proteins.faa` – wyrównanie sekwencji RB1;
- `aligned_selected_proteins_e2f.faa` – wyrównanie sekwencji E2F;
- pliki `*_simple_name*` – wersje z uproszczonymi nazwami;
- `RB1_alignment.fasta` i `RB1_correctednames.fasta` – dodatkowe pliki wyrównania RB1.

### 5. Rekonstrukcja i prezentacja drzew

Na podstawie wyrównań zrekonstruowano drzewa w IQ-TREE. Zastosowano automatyczny wybór modelu ewolucji oraz ocenę wsparcia rozgałęzień metodami UFBoot i SH-aLRT. Dla RB1 porównano również drzewa uzyskane z modelami Q.MAMMAL+G4 i Q.PFAM+G4.

Wizualizacje drzew pokolorowano według grup taksonomicznych. Dodatkowo część drzew RB1 przedstawia adnotacje domen białkowych.

- **`wyniki/eins_trees/`** zawiera wizualizacje drzew RB1 i E2F, w tym drzewa dla ssaków, wersje z wartościami wsparcia oraz drzewa RB1 kolorowane według domen.
- **`wyniki/drzewa/`** zawiera wcześniejsze i alternatywne rekonstrukcje, pliki drzew, raporty IQ-TREE oraz ich wizualizacje.

W drzewach z adnotacjami domen uwzględniono RB_A, RB_B, Rb_C i DUF3452. Informacje o domenach pochodziły z bazy NCBI CDD.

### 6. Analiza konserwatywności sekwencji

Wyrównanie RB1 wykorzystano do wskazania pozycji i regionów o wysokim stopniu zachowania. Analizę przeprowadzono dla całego zbioru, a dokładniejsze porównania wykonano osobno dla naczelnych i płazów. W obrębie naczelnych uwzględniono identyczność aminokwasów oraz occupancy, czyli obecność aminokwasu w danej kolumnie wyrównania.

Wyniki tej części opisano w raporcie projektu. W repozytorium znajdują się sekwencje i wyrównania potrzebne do analizy, natomiast osobne pliki z tabelami lub eksportami z Jalview nie są widoczne w obecnej strukturze repozytorium.

### 7. Porównanie wybranych struktur białka

W raporcie porównano przewidywane struktury RB1 pobrane z AlphaFoldDB dla wybranych par gatunków. Struktury zestawiono w PyMOL i opisano za pomocą wartości RMSD.

W obecnej strukturze repozytorium nie ma osobnego katalogu z plikami struktur ani projektem PyMOL; tę część należy traktować jako analizę opisaną w raporcie.

## Najważniejsze obserwacje

- Wśród analizowanych naczelnych sekwencje RB1 wykazywały wysoką identyczność: średnio **98,56%**.
- Porównanie modeli Q.MAMMAL+G4 i Q.PFAM+G4 zachowało **60 z 70** porównywanych kladów wewnętrznych, choć część szczegółowych relacji różniła się między drzewami.
- Drzewa RB1 i E2F przedstawiały zbliżony ogólny obraz relacji w głównych grupach kręgowców; niektóre rozgałęzienia, zwłaszcza wśród blisko spokrewnionych gatunków, miały słabe wsparcie.
- Raport opisuje także podobieństwo wybranych przewidywanych struktur RB1, mimo różnic w sekwencjach.

Wyniki szczegółowe, ilustracje i interpretacja znajdują się w raporcie projektu. Notebook **`kod.ipynb`** dokumentuje kolejne etapy pracy z danymi i analizę bioinformatyczną.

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
    │   └── wizualizacje drzew
    ├── eins_trees/
    |   └── wizualizacje drzew RB1 i E2F
    └── porownania/
        └── porównania białek RB1 od wybranych par ryb i naczelnych
```

**`kod.ipynb`** jest głównym notatnikiem projektu. Katalog **`dane/`** zawiera metadane, identyfikatory genów i wybrane sekwencje wejściowe. Katalog **`wyniki/`** gromadzi wyrównania, pliki drzew, raporty i gotowe wizualizacje.

Nie wszystkie pliki pośrednie tworzone w trakcie analizy są przechowywane w repozytorium. Część komórek notebooka pobiera dane z NCBI lub odwołuje się do plików przygotowywanych w toku analizy.

## Wykorzystane narzędzia i źródła danych

- **NCBI** – dane o genach, ortologach i sekwencjach;
- **MAFFT** – wyrównywanie sekwencji;
- **IQ-TREE** – rekonstrukcja drzew filogenetycznych;
- **NCBI Conserved Domain Database (CDD)** – informacje o domenach białkowych;
- **Jalview** – przegląd wyrównań i analiza konserwatywności;
- **AlphaFoldDB** i **PyMOL** – przewidywane struktury i ich porównanie.

## Autorzy

**Karina Dal i Maria Wilusz**
