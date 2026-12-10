1. Display the column names with numbers:
   `head -n 1 2014-01_JA.tsv | tr '\t' '\n' | nl -ba`
   Output:
   `     1  File
     2  Creator
     3  Issue
     4  Volume
     5  Journal
     6  ISSN
     7  ID
     8  Citation
     9  Title
    10  Place Labe
    11  Language
    12  Publisher
    13  Date
   `
Counting articles in each file:
Command: `for f in *.tsv; do
    echo "$f: $(($(wc -l < "$f") - 1)) articles"
done`
Output:
   `2014-01-31_JA-africa.tsv: 13711 articles
2014-01-31_JA-america.tsv: 27391 articles
2014-01_JA.tsv: 507731 articles
2014-02-02_JA-britain.tsv: 5374 articles
`  
Checking the header of each file:
Commands: `for f in *.tsv; do
    echo "$f"
    head -n 1 "$f"
done`  
Output:  
`2014-01-31_JA-africa.tsv
File    Creator Issue   Volume  Journal ISSN    ID      Citation        Title   Place Labe      LanguagePublisher        Date
2014-01-31_JA-america.tsv
File    Creator Issue   Volume  Journal ISSN    ID      Citation        Title   Place Labe      LanguagePublisher        Date
2014-01_JA.tsv
File    Creator Issue   Volume  Journal ISSN    ID      Citation        Title   Place Labe      LanguagePublisher        Date
2014-02-02_JA-britain.tsv
File    Creator Issue   Volume  Journal ISSN    ID      Citation        Title   Place Labe      LanguagePublisher        Date
`  
The files all have the same header.

3. Count  articles without a language:
Command:` awk -F '\t' 'NR > 1 && $11 == "" {count++} END {print count+0}' 2014-01_JA.tsv`
Output:`36100`
Check what languages are there and how often:
Commands:`awk -F '\t' 'NR > 1 {if ($11 == "") $11 = "[Missing]"; print $11}' 2014-01_JA.tsv | sort | uniq -c | sort -nr`
Output:` 403284 eng
  40155 fre
  36100 [Missing]
  28192 ger`  



   
