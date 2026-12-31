# Helivo

Operační systém s vlastním vzhledem, instalací a obnovou, postavený na Linuxu.

![Plocha systému Helivo](nahled.png)

V tomto repozitáři jsou **aktualizace**. Nainstalovaný systém si je odsud stahuje sám, není potřeba nic stahovat ručně.

## Jak aktualizace fungují

1. Helivo si přečte `stabilni.json` a ověří jeho podpis (Ed25519, `stabilni.json.podpis`). Veřejný klíč je součástí systému.
2. Když je k dispozici nová verze, ukáže oznámení. Nic se neinstaluje bez potvrzení.
3. Stažený balík porovná s kontrolním součtem v podepsaném popisu.
4. Před instalací uloží měněné soubory. Když se něco nepovede, vrátí je zpátky. Vrátit předchozí verzi jde i ručně.

## Z čeho je Helivo postavené

Základ tvoří balíčky Ubuntu 24.04 a prostředí KDE Plasma, každý program má vlastní licenci. Aktualizace obsahují programy `kexec` a `vmcore-dmesg` z balíčku [kexec-tools](https://launchpad.net/ubuntu/+source/kexec-tools/1:2.0.28-0ubuntu3) (GPL 2, zdrojový kód je na odkazu). Helivo není produkt společnosti Canonical ani KDE a není jimi podporováno.

Snímek nahoře používá fotografii *Halifax Sunset*, Vlad Drobinin, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/).

Systém je ve vývoji a zatím se zkouší jen ve virtuálním počítači.
