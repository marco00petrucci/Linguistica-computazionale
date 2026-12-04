# Linguistica computazionale

Progetto per l'esame di Linguistica Computazionale 2021/2022

Analisi del testo usando Python e il modulo NLTK.

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://verbose-eureka-r5659qjpx76cwp9.github.dev/)

## Funzionamento

1. Apri il repository in **GitHub Codespaces** cliccando sul badge qui sopra oppure su **<> Code -> Codespaces**.
2. Nel terminale installa le dipendenze e scarica i dati richiesti da NLTK:
   ```bash
   pip install -r requirements.txt
   python -c "import nltk; nltk.download('punkt_tab'); nltk.download('averaged_perceptron_tagger_eng'); nltk.download('maxent_ne_chunker_tab'); nltk.download('words')"
   ```
3. Esegui uno dei due script passando i file `.txt` da confrontare:
   ```bash
   python programma_1.py covid.txt pride_and_prejudice.txt
   ```
   oppure
   ```bash
   python programma_2.py covid.txt pride_and_prejudice.txt
   ```

Gli output di esempio generati su `covid.txt` e `pride_and_prejudice.txt` sono disponibili anche nei file `output_p1.txt` e `output_p2.txt`.
