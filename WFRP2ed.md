# Makra Roll20 do WFRP 2e

Większość rzutów z kart postaci można zapisać w formie makra. Wystarczy przeciągnąć przycisk służący do rzucania na dół karty (pojawi się pasek z napisem "Dodaj rzut do szybkiego paska makr"). Te makra są przypisane do danej postaci i zawsze wykorzystują statystyki z jej karty. Makro pojawi się na dole ekranu. Można edytować ich nazwę i kolor prawym przyciskiem myszy oraz zmieniać kolejność przeciągając je. Aby usunąć makro z listy wystarczy przesunąć je poza pasek.

Roll20 pozwala też tworzyć bardziej zaawansowane i uniwersalne makra. W dalszej części będą przykłady funkcji, które możesz wykorzystać we własnych grach.

Jak utworzyć zaawansowane makro:
1. Wejść do wybranej gry
2. Otworzyć pole Kolekcja 
3. Makra -> "Dodaj"
4. W polu Edycji Makra:
   - Wpisać nazwę makra
   - Wkleić kod do pola Akcje
   - W przypadku **makr tokenów** zaznaczyć "Pokazać jako akcję żetonu?"
   - Zapisać zmiany
5. W przypadku **makr globalnych** zaznaczyć przy utworzonym wpisie "W pasku"
6. Gotowe. Makro powinno pojawić się na górze ekranu po zaznaczeniu dowolnego tokenu.




## Makra globalne

Te makra są niezależne od statystyk postaci i są zawsze widoczne w pasku na dole ekranu.

### Krytyk
Rzut na trafienie krytyczne.
```yaml
&{template:whfrp2e} {{title=Critical Roll}} {{attacktype=^{CRITICAL}}} {{critlocation=[[?{Hit Location|Head,1|Right Arm,2|Left Arm,3|Body,4|Right Leg,5|Left Leg,6}]]}} {{critvalue=[[?{Critical Value|1,1|2,2|3,3|4,4|5,5|6,6|7,7|8,8|9,9|10,10}]]}} {{critroll=[[1d100]]}}
```

## Makra tokenów

Te makra wykorzystują statystyki postaci reprezentowanych przez token i pojawiają się na górze ekranu po zaznaczeniu tokena na mapie. Makra tokenów sortują się alfabetycznie, dlatego przy niektórych podana jest propozycja nazwy która automatycznie ustawi je w odpowiedniej kolejności (np. `⠁WW`, `⠂US`).

Wybrany token musi mieć przypisaną kartę postaci WFRP2, inaczej makro będzie wyrzucać błędy.

Makra respektują ustawioną w karcie postaci widoczność rzutów (widoczne dla wszystkich / tylko dla MG). Jeśli chcesz żeby wyniki rzutów zawsze były widoczne, usuń `@{selected|Whisper}` z kodu makra.

### Inicjatywa
Inicjatywa
Rzuca 1d10 + Zręczność i dodaje do trackera kolejności tury.
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=^{INITIATIVE}}} {{character_name=@{selected|character_name}}} {{inittest=[[1d10+(@{selected|Agility})&{tracker}]]}}
```

### Unik
Rzuca na Unik zaznaczonej postaci.
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=^{DODGE-BLOW}}} {{skill=^{ADVANCED-SKILL}}} {{character_name=@{selected|character_name}}} {{target=[[@{selected|AdvSkill_Dodge_Blow}+@{selected|AdvSkill_Dodge_Blow_Talents}+@{selected|AdvSkill_Dodge_Blow_Misc}+?{@{selected|translation_modifier}|0}]]}} {{skilltest=[[1d100]]}}
```

---
### Cechy główne
Testy cech głównych.
#### WW
Walka wręcz.
Nazwa: `⠁WW`
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=^{WEAPON-SKILL}}} {{character_name=@{selected|character_name}}} {{target=[[@{selected|WeaponSkill}+?{@{selected|translation_modifier}|0}]]}} {{chartest=[[1d100]]}}
```

#### US
Umiejętności strzeleckie. Nazwa: `⠂US`
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=^{BALLISTIC-SKILL}}} {{character_name=@{selected|character_name}}} {{target=[[@{selected|BallisticSkill}+?{@{selected|translation_modifier}|0}]]}} {{chartest=[[1d100]]}}
```

#### K
Krzepa. Nazwa: `⠄K`
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=^{STRENGTH}}} {{character_name=@{selected|character_name}}} {{target=[[@{selected|Strength}+?{@{selected|translation_modifier}|0}]]}} {{chartest=[[1d100]]}}
```

#### Odp
Odporność. Nazwa: `⠈Odp`
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=^{TOUGHNESS}}} {{character_name=@{selected|character_name}}} {{target=[[@{selected|Toughness}+?{@{selected|translation_modifier}|0}]]}} {{chartest=[[1d100]]}}
```

#### Zr
Zręczność. Nazwa: `⠐Zr`
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=^{AGILITY}}} {{character_name=@{selected|character_name}}} {{target=[[@{selected|Agility}+?{@{selected|translation_modifier}|0}]]}} {{chartest=[[1d100]]}}
```

#### Int
Inteligencja. Nazwa: `⠠Int`
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=^{INTELLIGENCE}}} {{character_name=@{selected|character_name}}} {{target=[[@{selected|Intelligence}+?{@{selected|translation_modifier}|0}]]}} {{chartest=[[1d100]]}}
```

#### SW
Siła woli. Nazwa: `⡀SW`
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=^{WILL-POWER}}}{{character_name=@{selected|character_name}}}  {{target=[[@{selected|WillPower}+?{@{selected|translation_modifier}|0}]]}} {{chartest=[[1d100]]}}
```

#### Ogd
Ogłada. Nazwa: `⢀Ogd`
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=^{FELLOWSHIP}}} {{character_name=@{selected|character_name}}} {{target=[[@{selected|Fellowship}+?{@{selected|translation_modifier}|0}]]}} {{chartest=[[1d100]]}}
```
----

### Krwawienie
Wynik powyżej 80 to śmierć z wykrwawienia.
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=Krwawienie}} {{character_name=@{selected|character_name}}} {{target=[[80]]}} {{bloodloss=[[1d100]]}}
```

----

### Ataki 
Przykłady wykorzystują pierwszą broń wpisaną na karcie. Aby skorzystać z innej broni, wystarczy zmienić numer przy wszystkich własnościach broni w kodzie (`meleeweaponname1`, `meleetohit1`, `meleequalities1`, `rangeweaponname1`, `rangetype1` itp.)

#### Atak bronią białą 1
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=@{selected|meleeweaponname1}}} {{character_name=@{selected|character_name}}} {{attacktype=^{MELEE}}} {{target=[[@{selected|meleetohit1}+?{@{selected|translation_modifier}|0}]]}} {{attacktest=[[1d100]]}} {{qualities=@{selected|meleequalities1}}}
```

#### Obrażenia broni białej 1
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=@{selected|meleeweaponname1}}} {{character_name=@{selected|character_name}}} {{attacktype=^{DAMAGE}}} {{damage=[[1d10+@{selected|StrengthBonus}+@{selected|meleedmg1}]]}} {{impact=[[@{selected|meleeimpact1}]]}} {{impactdamage=[[1d10+@{selected|StrengthBonus}+@{selected|meleedmg1}]]}} {{qualities=@{selected|meleequalities1}}}
```

#### Parowanie bronią białą 1
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=@{selected|meleeweaponname1}}} {{character_name=@{selected|character_name}}} {{attacktype=^{PARRY}}} {{target=[[@{selected|meleetohit1}+@{selected|meleedefensive1}+?{@{selected|translation_modifier}|0}]]}} {{parrytest=[[1d100]]}} {{qualities=@{selected|meleequalities1}}}
```

#### Atak bronią dystansową 1
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=@{selected|rangeweaponname1}}} {{character_name=@{selected|character_name}}} {{attacktype=^{RANGED}}} {{target=[[@{selected|rangetohit1}+?{@{selected|translation_modifier}|0}]]}} {{attacktest=[[1d100]]}} {{qualities=@{selected|rangequalities1}}} {{range=@{selected|weaponrange1}}} {{ammo=@{selected|rangeammo1}}}
```

#### Obrażenia broni dystansowej 1
```yaml
@{selected|Whisper} &{template:whfrp2e} {{title=@{selected|rangeweaponname1}}} {{character_name=@{selected|character_name}}} {{attacktype=^{DAMAGE}}} {{damage=[[1d10+@{selected|rangetype1}+@{selected|rangedmg1}]]}} {{impact=[[@{selected|rangeimpact1}]]}} {{impactdamage=[[1d10+@{selected|rangetype1}+@{selected|rangedmg1}]]}} {{qualities=@{selected|rangequalities1}}} {{range=@{selected|weaponrange1}}} {{ammo=@{selected|rangeammo1}}}
```

## Addendum: Jak tworzyć nowe makra
Przydatna jest [dokumentacja makr Roll20](https://help.roll20.net/hc/en-us/articles/360037256794-Macros-Token-Actions#Macros-UsingaSelectedTokenwithaMacro).

Makra tokenów naśladujące rzuty z karty można łatwo stworzyć, wykorzystując narzędzie Zbadaj Element w przeglądarce. Wystarczy nakierować kursor na przycisk do rzucania w dowolnej karcie. Przyciski mają taką formę:

```html
<button type="roll" class="sheet-roll btn ui-draggable" name="roll_Weapon_Skill" value="@{Whisper} &{template:whfrp2e} {{title=^{WEAPON-SKILL}}} {{character_name=@{character_name}}} {{target=[[@{WeaponSkill}+?{@{translation_modifier}|0}]]}} {{chartest=[[1d100]]}}"></button>
```

Wystarczy wyciągnąć kod wpisany jako wartość `value="<kod>"` i zamienić wystąpienia `@{` na `@{selected|`, aby móc korzystać z cech zaznaczonego tokenu.

