# Cydia / Sileo repository template

Put jailbreak `.deb` packages in `repo/debs/`. GitHub Actions generates flat APT indexes (`Packages`, `Packages.gz`, and `Packages.bz2`) at the published site root whenever `repo/` changes.

## Add a package

```sh
cp /path/to/package.deb repo/debs/
git add repo/debs/
git commit -m "Add jailbreak package"
git push
```

Edit `repo/Release` by hand when changing the repository metadata. The workflow deploys the contents of `repo/` to GitHub Pages and regenerates the package indexes on every publish. Optional files such as `CydiaIcon.png`, `sileo-featured.json`, and `depictions/` can also be placed in `repo/`.

To generate the indexes locally from `repo/`, run:

```sh
dpkg-scanpackages -m debs /dev/null > Packages
gzip -9kf Packages
bzip2 -9kf Packages
```

`dpkg-scanpackages` is provided by `dpkg-dev` (`sudo apt install dpkg-dev` on Debian/Ubuntu or `brew install dpkg` on macOS).

## Use the repository

Add this flat-repository source in Cydia or Sileo:

<https://hiroki147.github.io/apt-repo-template/>

For APT source-list format, use:

```text
deb [trusted=yes] https://hiroki147.github.io/apt-repo-template/ ./
```

The repository metadata is unsigned. Add only repositories you trust.

The [package browser](https://hiroki147.github.io/apt-repo-template/) lists available packages, shows their metadata, and provides direct `.deb` downloads.

## Enable GitHub Pages

Before the first deployment, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. Then rerun **Publish APT repository** from the Actions tab if needed.

---

# Cydia / Sileo リポジトリテンプレート

脱獄用 `.deb` パッケージを `repo/debs/` に置くと、GitHub Actions がフラット形式の APT 索引（`Packages`、`Packages.gz`、`Packages.bz2`）を公開サイトのルートに自動生成します。

## パッケージを追加する

```sh
cp /path/to/package.deb repo/debs/
git add repo/debs/
git commit -m "脱獄用パッケージを追加"
git push
```

リポジトリ情報を変更する場合は `repo/Release` を手動で編集してください。`repo/` の変更を push すると、ワークフローが索引を再生成して GitHub Pages に公開します。`CydiaIcon.png`、`sileo-featured.json`、`depictions/` などの任意ファイルも `repo/` に配置できます。

`repo/` 内で索引を手動生成する場合:

```sh
dpkg-scanpackages -m debs /dev/null > Packages
gzip -9kf Packages
bzip2 -9kf Packages
```

`dpkg-scanpackages` は `dpkg-dev` に含まれます（Debian/Ubuntu では `sudo apt install dpkg-dev`、macOS では `brew install dpkg`）。

## リポジトリを利用する

Cydia または Sileo に次の URL を登録してください。

<https://hiroki147.github.io/apt-repo-template/>

APT の source-list 形式では次のように指定します。

```text
deb [trusted=yes] https://hiroki147.github.io/apt-repo-template/ ./
```

リポジトリのメタデータには署名がありません。信頼できるリポジトリのみ追加してください。

[パッケージ閲覧ページ](https://hiroki147.github.io/apt-repo-template/)では、公開中のパッケージの検索、情報の確認、`.deb` ファイルの直接ダウンロードができます。

## GitHub Pages を有効にする

初回の公開前に、リポジトリの **Settings → Pages → Build and deployment → Source** で **GitHub Actions** を選択してください。必要に応じて **Actions** タブから **Publish APT repository** を再実行してください。
