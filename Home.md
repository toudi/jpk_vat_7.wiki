Klient do generowania oraz wysyłki plików JPK VAT z deklaracją.

Jeśli chcesz dowiedzieć się czegoś więcej na temat struktury samego JPK, możesz przejrzeć dokumentację z poniższego PDF'a:

[https://www.podatki.gov.pl/media/6169/broszura-informacyjna-jpk-vat-z-deklaracja.pdf](https://www.podatki.gov.pl/media/6169/broszura-informacyjna-jpk-vat-z-deklaracja.pdf)

Dodatkowo, jeśli uda Ci się wygenerować JPK a chciałbyś zaoszczędzić na czasie wysyłki, sprawdź zgodność JPK ze schematem:

```
xmllint --schema schemat.xsd moj-plik-jpk.xml --noout
```

schemat możesz znaleźć tutaj:

[http://crd.gov.pl/wzor/2020/05/08/9393/schemat.xsd](http://crd.gov.pl/wzor/2020/05/08/9393/schemat.xsd)

Proszę użyć menu po prawej aby przeglądać poszczególne sekcje szczegółowo.