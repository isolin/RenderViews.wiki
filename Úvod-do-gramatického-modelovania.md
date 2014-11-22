Gramatiky pre procedurálne modelovanie sa začali používať v 70-tych rokoch. Ich popularita stúpala aj klesala. V poslednom desaťročí zažívajú renesanciu a tešia sa čoraz väčšej obľube. Dôvody pre použivanie gramatík su najmä:
* **Abstrakcia** Malý objem dát popisuje mnoho variácií
* **Recyklácia** Pravidlá sa dajú použiť pri tvorbe ďalších modelov
* **Popisnosť** Pravidlá dodávajú geometrickým operáciam zmysel

# Základné princípy
_Gramatika_ je súbor pravidiel, ktoré menia objekty v scéne. Každé pravidlo má presne defnované aké objekty môže meniť a akým spôsobom ich mení. Zatiaľ si veľmi neformálne môžeme predstaviť pravidlo, ktoré končeku halúzky pridá púčik. Gramatike musíme zadať neprázdnu _počiatočnú scénu_, na ktorej bude pracovať až kým sa všetky objekty nedostanú do _finálneho_ stavu. Finálny stav objekto sa dá určiť pomocou podmienok typu "Každý púčik je finálny", nastane však aj vtedy, keď sa daný objekt už nedá pozmeniť žiadnym pravidlom. Gramatika sa ľahko môže zacykliť, preto zvykneme po istom počte odvodení vyhlásiť scénu za finálnu.

# Triedy pravidiel
Pravidlá budeme triediť do niekoľkých skupín, podľa toho akým spôsobom menia objekty v scéne. 
1. Afínne transformácie (Posuň, Otoč, ...)
2. Vzhľad (Farba, odlesky, vyžarovanie, ...)
3. Význam (Symbol, Atribúty, ...)
4. Generatívne (Delenie, štiepenie, rast)
5. časom pribudnú aj ďalšie

# Parametrizácia
Každá trieda pravidiel má pevne danú množinu parametrov pre svoje pravidlá. Napríklad pravidlá triedy `Translate` budú mať parametre `dx`, `dy`, `dz`, kým pravidlá triedy `Color` budú mať parametre `r`, `g`, `b`, `a`. Ak by sme zadávali parametre pravidiel napevno (a nepoužili nerozhodnosť), gramatika by vždy generovala tú istú scénu. Preto sa pri jednoduchej parametrizácií zvyknú zadávať intervaly z ktorých sa náhodne vyberú hodnoty, napr. `Color(Rnd(0.9, 1.0), Rnd(0.0, 0.3), Rnd(0.0, 0.3))` zmení farbu na odtieň červenej. Zložitejšia parametrizácia môže byť založená na výpočte funkcií ako `Color(() => {var g = Rnd(0.0, 0.3); return new Vec3(Rnd(0.9, 1.0), g, 0.3 - g)})`. Parametrizácia je silný nástroj pre lokálne variácie, čisto parametricý systém nemôžeme označiť za procedurálne modelovanie. Chýbajú totiž topologické variácie, ktoré určujú štruktúru objektov aj ich rozmiestnenie v scéne.

# Nerozhodnosť
Často sa stáva, že niektorý objekt v scéne môže meniť viacero pravidiel. Vtedy sa gramatika náhodne rozhodne, ktoré z nich použije. Pravidlá môžu mať zadanú váhu, ktorá je zohľadnená pri pravdepodobnostnom výbere. Gramatiky v ktorých sa na rovnaký objekt môže použiť viacero pravidiel nazývame _nedeterministické_. Väčšina gramatík je nedeterministických a nedeterminizmus je najdôležitejším prostriedkom pre vytváranie variácií v štruktúre.