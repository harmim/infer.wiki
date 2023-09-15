Možná budoucí práce (v náhodném pořadí):

- Propojení s dynamickou analýzou ve frameworku ANaConDA. Atomer najde kontrakty, které porušují atomicitu. ANaConDA potom zaměří svoji analýzu pouze na tyto nalezené kontrakty. Otázka je, jak přesně předávat informace z Atomeru do ANaConDA. Při hledání programů pro experimenty se soustředit na C programy, které mají ideálně nějaký test suite, aby na tom ANaConDA šla spustit.

- Uvažovat o implemantaci čtení a zápisů do proměnných v Atomeru. Tzn. neuvažovat pouze volání funkcí. Takhle by se potom daly hledat i data races.

- Vyřešit nějak případy, kdy ve wrapperech nad zámky se zamykání/odemykání objevuje pod nějakou (tou stejnou) podmínkou. Tohle v analýze povede např. k tomu, že se uvažuje i případy, že odemykací wrapper zamkne, ale zamykací wrapper neodemkne. To by se reálně nemělo stát, když je ta podmínka pro zamčení/odemčení stejná. Vyřešit to možná tak, že si při zamykání/odemykání pamatovat (tu nejvíce) zanořenou podmínku a přidávat si ji k informaím o zámcích?