### 1. Shape  
*Display the column names with numbers:*  
Command: `head -n 1 2014-01_JA.tsv | tr '\t' '\n' | nl -ba`  
Output:
```
     1  File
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
   ```

*Counting articles in each file:*  
Command: `for f in *.tsv; do
    echo "$f: $(($(wc -l < "$f") - 1)) articles"
done`  
Output:
 ```2014-01-31_JA-africa.tsv: 13711 articles
2014-01-31_JA-america.tsv: 27391 articles
2014-01_JA.tsv: 507731 articles
2014-02-02_JA-britain.tsv: 5374 articles
```

*Checking the header of each file:*  
Commands: `for f in *.tsv; do
    echo "$f"
    head -n 1 "$f"
done`  
Output:  
```2014-01-31_JA-africa.tsv
File    Creator Issue   Volume  Journal ISSN    ID      Citation        Title   Place Labe      LanguagePublisher        Date
2014-01-31_JA-america.tsv
File    Creator Issue   Volume  Journal ISSN    ID      Citation        Title   Place Labe      LanguagePublisher        Date
2014-01_JA.tsv
File    Creator Issue   Volume  Journal ISSN    ID      Citation        Title   Place Labe      LanguagePublisher        Date
2014-02-02_JA-britain.tsv
File    Creator Issue   Volume  Journal ISSN    ID      Citation        Title   Place Labe      LanguagePublisher        Date
`
```
The files all have the same header.

### 2. Missing values  
*Count  articles without a language:*  
Command:` awk -F '\t' 'NR > 1 && $11 == "" {count++} END {print count+0}' 2014-01_JA.tsv`  
Output:`36100`  
There are 36100 articles without a language.  
  
*Check what languages are there and how often:*  
Commands:`awk -F '\t' 'NR > 1 {if ($11 == "") $11 = "[Missing]"; print $11}' 2014-01_JA.tsv | sort | uniq -c | sort -nr`  
Output:  
>` 403284 eng
  40155 fre
  36100 [Missing]
  28192 ger`
>
There are 403284 articles in English, 40155 in French, 28192 in German and 36100 articles without an assigned language.  

### 3. Years 
*Counting articles per year:*  
Command: `awk -F '\t' 'NR > 1 {print substr($13,1,4)}' 2014-01_JA.tsv | sort | uniq -c | sort -nr`  
Output:
```
  30813 1997
  28215 1998
  27968 1996
  27916 2002
  27335 2001
  27073 1999
  26266 2003
  26129 2005
  26117 2000
  25831 2008
  25755 1995
  25439 2004
  25264 2009
  24912 2010
  24788 2011
  24681 2007
  24556 2006
  22370
  21804 2012
   8430 2013
   3322 1994
   2177 1993
    546 1992
     20 2077
      1 1991
      1 1990
      1 1989
      1 1987
```
*Finding suspicious year:*  
Command: `awk -F '\t' 'NR > 1 && substr($13,1,4) ~ /^[0-9]+$/ && (substr($13,1,4)+0 < 1500 || substr($13,1,4)+0 > 2026) {print "Year:", substr($13,1,4), "| Journal:", $5, "| Date:", $13}' 2014-01_JA.tsv`  
Output:
```
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
Year: 2077 | Journal: FRANCAIS DANS LE MONDE | Date: 2077
```
Yeear 2077 is in the far future.  
*Counting affected journals:*  
Command: `awk -F '\t' 'NR > 1 && substr($13,1,4) == "2077" {print $5}' 2014-01_JA.tsv | sort | uniq -c | sort -nr`  
Output: `     20 FRANCAIS DANS LE MONDE`  
There are 20 affected journals.





   
