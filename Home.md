# Jakelun luominen

Python-sovellus vaatii käyttäjältä Python-tulkin toimiakseen. Jos halutaan tehdä ilman tulkkia toimiva sovellus, luodaan asennuspaketti, joka sisältää Python-linkkikirjaston (dll) ja tarvittavat Python-kirjastot ja -modulit sekä muut sovelluksen käyttämät tiedostot. Asennuspaketin lisäksi voidaan luoda asennusohjelma (installer).

## Jakelu Github-repositoriosta
Github on tarkoitettu ensisijaisesti lähdekoodin versiohallintaa ja sovelluskehittäjien yhteistoimintaa varten. Sitä voi myös käyttää sovellusten jakelemiseen. **Code**-sivun oikeassa reunassa on välineet sovelluksen jakelua varten:

![image](https://user-images.githubusercontent.com/24242044/218303934-ec841b41-107c-455d-80ce-dd94be6d640d.png)

Sovelluksen voi julkaista **Release**-sivulta, joka aukeaa klikkaamalla edellisen kuvan Release-sanaa. Se näyttää seuraavalta:

![image](https://user-images.githubusercontent.com/24242044/218304141-1edbe1ae-795e-484b-904d-383bb713ec68.png)


## Työvaiheet
1. Kloonataan repositorio paikalliselle koneelle.
2. Luodaan Python-virtuaaliympäristö.
3. Päivitetään `pip` uusimpaan versioon.
4. Ladataan tarvittavat ulkoiset kirjastot `pip`-komentojen avulla.
5. Lisätään `pyinstaller`-työkalu exe-tiedoston luontiin.
6. Luodaan esiversio ohjelmasta (first build).
7. Määritellään ohjelman tarvitsemat tiedostot `.spec`-tiedostoon.
8. Luodaan lopullinen sovellus `spec`-tiedoston pohjalta.
9. Luodaan sovelluksen asennusohjelma
10. Julkaistaan lähdekoodi, sovellus ja asennusohjelma Releases-sivulla. 

### Virtuaaliympäristön luominen
Jotta sovelluksen vaatimat kirjastot eivät sotkisi koneen muiden Python-ohjelmien toimintaa, luodaan virtuaaliympäristö, jonka Python-tulkkia käytetään sovelluksen ohjelmoinnissa, ja johon lisäkirjastot asennetaan.
Virtuaaliympäristö luodaan terminaalissa komennolla `python -m venv venv`. Komento luo hakemiston `venv`. Sen alihakemistosta löytyy aktivointikomento `Activate.ps1` joka käynnistetään terminaalissa komennolla `...\venv\Scripts> .\Activate`. Merkintä `...` tarkoittaa polun alkuosaa, joka riippuu siitä, mihin hakemistoon repositorio on kloonattu. Aktivoinnin jälkeen vaihdetaan Python-tulkiksi `venv`-hakemiston Python tulkki:

![image](https://user-images.githubusercontent.com/24242044/218056845-51bf3a58-7521-4651-b92a-bd75e5f49797.png)

### Kirjastojen lataaminen
Sovellus saattaa käyttää kirjastoja. Python-terminologiassa kaikki Python-tiedostot, joita ohjelma käyttää, ovat moduuleja (module). Yleisesti käytetään kuitenkin termiä kirjasto, kun tarkoitetaan erikseen ladattavaa Python tiedostoa, jonka joku toinen on kirjoittanut yleiseen käyttöön. Kirjasto voi olla ulkoinen kirjasto, joka on otettava käyttöön erikseen asentamalla tai sisäinen kirjasto, joko tulee Python-tulkin mukana.

Esimerkiksi jos sovellus tarvitsee **Qt**-käyttöliittymän kirjastoja, ne asennetaan komennolla `pip install PyQt5`. Ennen kirjastojen asennusta kannattaa päivittää kirjastojen asennusohjelma komennolla `pip install --upgrade pip`.

> :bulb: Jos osallistut useamman hengen ohjelmointiprojektiin, voit helpottaa kollegoiden työtä luomalla listan tarvittavista kirjastoista. Sen voi luoda terminaalissa komennolla: `pip freeze > reguirements.txt`. Kollegasi voivat tämän jälkeen tuoda omaan virtuaaliympäristöönsä tarvittavat kirjastot komennolla: `pip install -r requirements.txt`. **pip freeze**-komennon jälkeen tuleva `>`-merkki ohjaa komennon tulosteen tiedostoon. Sitä voi käyttää muissakin tilanteissa tallentamaan jonkin komennon tulokset tiedostoon.

### Pyinstaller

Ohjelman avulla luodaan ajettava tiedosto Python-projektista. Se asennetaan komennolla `pip install -U pyinstaller`. `-U`-argumentti (Upgrade) varmistaa sen, että käyttöön tulee työkalun uusin versio. Sovelluksen pääohjelman ( maintainGui.py) avulla luodaan esimääritys tulevasta sovelluksesta komennolla `pyinstaller maintainGui.py` Se luo `build` ja `dist` hakemistot, joihin ohjelman ajokelpoinen koodi luodaan. Projektin juurihakemistoon luodaan `spec`-tiedosto, esimerkissä `maintainGui.spec` tiedostoa muokkaamalla sisällytetään tarvittavat muut tiedostot asennusohjelmaan.

```
# -*- mode: python ; coding: utf-8 -*-


block_cipher = None


a = Analysis(
    ['maintainGui.py'],
    pathex=[],
    binaries=[],
    datas=[('MainWindow.ui', '.'), ('dictionaryMaintain.py', '.'),
    ('default_theme.xml', '.'), ('my_theme.xml', '.'),
    ('dialogs.py', '.'), ('joukahainenDialog.ui', '.'),
    ('settingsDialog.ui', '.'), ('sizeDialog.ui', '.'),
    ('sanitizeDictionary.ui', '.'), ('settings.json', '.')],
    hiddenimports=[],
    hookspath=[],
    hooksconfig={},
    runtime_hooks=[],
    excludes=[],
    win_no_prefer_redirects=False,
    win_private_assemblies=False,
    cipher=block_cipher,
    noarchive=False,
)
pyz = PYZ(a.pure, a.zipped_data, cipher=block_cipher)

exe = EXE(
    pyz,
    a.scripts,
    [],
    exclude_binaries=True,
    name='maintainGui',
    debug=False,
    bootloader_ignore_signals=False,
    strip=False,
    upx=True,
    console=False,
``` 
`datas`-osioon lisätään asennukseen tarvittavat tiedostot, kuten python-moduulit, ui-tiedostot tai sovelluksen käyttämät datatiedostot. Jos halutaan poistaa Python-konsoli, asetetaan `console`-parametrin arvoksi `False`.

Kun `spec`-tiedosto on tallennettu, luodaan sovellus sen perusteella uudelleen komennolla `pyinstaller maintainGui.spec`. Tämän jälkeen `dist`-hakemistosta löytyy ajettava tiedosto sekä muut sovelluksen vaatimat tiedostot.

![image](https://user-images.githubusercontent.com/24242044/218104335-559819d9-1ff1-4bfa-8b25-22cde5e69b59.png)

## NSIS-asennusohjelma

Eräs suosituimmista asennusohjelmista on **null soft scriptable install system** NSIS. Ohjelman voi ladata osoitteesta https://nsis.sourceforge.io/Download. Yksinkertaisimmillaan sovellus tekee asennusohjelman käyttäjän määrittelemästä `zip`-tiedostosta. Tällöin ei kuitenkaan luoda käynnistysvalikon linkkejä, kuvakkeita työpöydälle tai asennuksen poisto-ohjelmaa (uninstaller). Mikäli halutaan näitä toimintoja, on luotava erillinen `.nsi`-skripti asennusohjelman määrittelemiseksi.

![image](https://user-images.githubusercontent.com/24242044/218305418-d20496b5-a46e-4e39-b43d-907b72b49961.png)


Seuraavassa koodikatkelmassa on esimerkki skriptin sisällöstä. Visual Studio Codeen voi ladata laajennuksen (NSIS by idleberg), jonka jälkeen Intelli Sense ymmärtää NSIS-skriptien syntaksin.

```nsis
# HUNSPELL DICTIONARY MAINTAINER INSTALLER WITH MODERN UI
# =======================================================

# Include Modern UI

  !include "MUI2.nsh"

# --- Include end

# General

  # Name and installer file name
  Name "Hunspell Dictionary Maintainer "
  OutFile "HSDMInstaller.exe"
  Unicode True

  # Default installation folder: user's application data directory
  InstallDir "$LOCALAPPDATA\Hunspell Dictionary Maintainer"
  
  # Get installation folder from registry if available (reinstall)
  InstallDirRegKey HKCU "Software\Hunspell Dictionary Maintainer" ""

  # Request application privileges for Windows Vista or later
  RequestExecutionLevel user

# --- General end

# Variable declarations

  Var StartMenuFolder

# --- Variable definitions end

# Interface Settings
  # Check if user really wants to abort
  !define MUI_ABORTWARNING

  # Show all languages, despite user's codepage
  !define MUI_LANGDLL_ALLLANGUAGES

# --- end Interface settings

# Language Selection Dialog Settings

  # Remember the installer language -> language not asked when installer restarted
  !define MUI_LANGDLL_REGISTRY_ROOT "HKCU" 
  !define MUI_LANGDLL_REGISTRY_KEY "Software\Hunspell Dictionary Maintainer" 
  !define MUI_LANGDLL_REGISTRY_VALUENAME "Installer Language"

# --- Language Selection Dialog Settings end

# Pages
  !insertmacro MUI_PAGE_WELCOME

  # License file containing the GNU GPL 3 information
  !insertmacro MUI_PAGE_LICENSE "LICENSE"

  !insertmacro MUI_PAGE_COMPONENTS
  !insertmacro MUI_PAGE_DIRECTORY
  
  # Start Menu Folder Page Configuration
  !define MUI_STARTMENUPAGE_REGISTRY_ROOT "HKCU" 
  !define MUI_STARTMENUPAGE_REGISTRY_KEY "Software\Hunspell Dictionary Maintainer" 
  !define MUI_STARTMENUPAGE_REGISTRY_VALUENAME "Start Menu Folder"
  
  !insertmacro MUI_PAGE_STARTMENU Application $StartMenuFolder
  
  !insertmacro MUI_PAGE_INSTFILES
  
  !insertmacro MUI_UNPAGE_CONFIRM
  !insertmacro MUI_UNPAGE_INSTFILES

# --- Pages end

```
Laajennus pystyy myös kääntämään skriptin suoraan Visual Studio Codesta käsin. Koko skripti on luettavissa **Code**-sivulla. NSIS-ohjelman mukana tulee kattava käyttöohje ja joitakin esimerkkejä. Esimerkit eivät kuitenkaan ole suoraan sovellettavissa todellisiin töihin, mutta auttavat NSIS:n toiminnan ymmärtämisessä.
