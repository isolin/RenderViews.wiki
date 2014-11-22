Gramatiky pre procedurálne modelovanie sa začali používať v 70-tych rokoch. Ich popularita stúpala aj klesala. V poslednom desaťročí zažívajú renesanciu a tešia sa čoraz väčšej obľube. Dôvody pre použivanie gramatík su najmä:
* **Abstrakcia** Malý objem dát popisuje mnoho variácií
* **Recyklácia** Pravidlá sa dajú použiť pri tvorbe ďalších modelov
* **Popisnosť** Pravidlá dodávajú geometrickým operáciam zmysel

# Základné princípy
_Gramatika_ je súbor pravidiel, ktoré menia objekty v scéne. Každé pravidlo má presne defnované aké objekty môže meniť a akým spôsobom ich mení. Zatiaľ si veľmi neformálne môžeme predstaviť pravidlo, ktoré končeku halúzky pridá púčik. Gramatike musíme zadať neprázdnu počiatočnú scénu, na ktorej bude pracovať až kým sa všetky objekty nedostanú do finálneho stavu. Finálny stav objekto sa dá určiť pomocou podmienok typu "Každý púčik je finálny", nastane však aj vtedy, keď sa daný objekt už nedá pozmeniť žiadnym pravidlom. Gramatika sa ľahko môže zacykliť, preto zvykneme po istom počte odvodení vyhlásiť scénu za finálnu.

# Nerozhodnosť
