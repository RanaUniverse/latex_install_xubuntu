
# Checking OS:
* Xubuntu 24.04.3 LTS (Minimal Installation)

The Things / Apps i neeed first to have for good os.

https://github.com/RanaUniverse/xubuntu_minimal_installation_settings


# Install Latex:
This repo is made for only texlive.
```
sudo apt install texlive
```
```
sudo apt install texlive-full
```


# How i get this dependencies & files.

```
sudo apt-get install --print-uris --yes texlive | grep ^\' | cut -d\' -f2 > packages_texlive.txt

mkdir dependencies_texlive

cd dependencies_texlive

wget -i ../packages_texlive.txt
```