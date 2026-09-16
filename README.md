# CASIO EX-word DATAPLUS 5/6/7 File manager

![](image.jpg)

This repository provides a file manager for CASIO EX-word electronic dictionaries running DATAPLUS 5/6/7.
It can browse internal storage and the SD card, create and delete files/folders, copy internal files to the SD card, format the SD card, and view any file in hex.
As the project is still under development, some features are not yet available, such as renaming and moving files.
Files copied to the SD card currently cannot be opened from the EX-word side, which is most likely a limitation of the EX-word system itself.
See [Progress](#progress) for details.

This project is based on [Gnuboy EX](https://github.com/brijohn/gnuboy-ex), which is licensed under the [GPL-2.0](COPYING).
In accordance with its licensing terms, this repository is also licensed under [GPL-2.0](COPYING).
See COPYING for details.

This repository uses the template provided by [brain-hackers/exword-template](https://github.com/brain-hackers/exword-template)

---

このリポジトリは CASIO 製電子辞書 EX-word の DATAPLUS 5/6/7 で動作するファイルマネージャーです。内部ストレージとSDカードの閲覧、ファイル・フォルダの作成と削除、内部データのSDカードへのコピー、SDカードのフォーマット、ファイルのバイナリ閲覧ができます。

まだ開発中のため、リネームや移動などの一部機能は利用できません。また、コピーしたファイルはEX-word側から閲覧できませんが、これはEX-wordの仕様によるものである可能性が高いです。詳しくは下記の [Progress](#progress) を参照してください。

GPL-2.0 でライセンスされている [Gnuboy EX](https://github.com/brijohn/gnuboy-ex) プロジェクトをベースに作成しているため、その規定に従い本リポジトリも [GPL-2.0](COPYING) でライセンスします。

本リポジトリは [brain-hackers/exword-template](https://github.com/brain-hackers/exword-template) というテンプレートを利用しています。

---

# Progress

- [x] show help
- [x] get file type and folder display properly
- [ ] Code sharing (library creation)
- [ ] display file size
- [x] show Internal and SD size
- [x] navigate into folders
- [x] create file / folders
- [ ] rename files/folders
- [x] copy internal files to SD card
- [ ] move files/folders
- [x] delete files/folders
- [x] format SD card
- [x] binary (hex) viewer for internal / SD files