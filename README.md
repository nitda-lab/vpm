# summerlab VPM listing

[summerlab](https://summerlab.booth.pm/) の VRChat 向けツールを
VCC（VRChat Creator Companion）から導入・更新するためのリポジトリです。
バージョン一覧の `vpm.json` と、各ツールのパッケージ zip だけを置いています。
**ツールのソースコードはここにはありません。**

## 導入方法

**登録は一度だけです。** 以後、ここに載っているツールはすべて VCC から追加・更新できます。

1. VCC を起動して **Settings** を開く（右上のバージョンが 2.1.0 以上であること）
2. **Packages** タブ → **Add Repository**
3. 次の URL を貼って **Add**

   ```
   https://nitda-lab.github.io/vpm/vpm.json
   ```

4. 確認ダイアログで **I Understand, Add Repository**

以後、プロジェクトの **Manage Project** に対象ツールが並び、
新しい版が出ると VCC 側に更新が表示されます。

## 収録ツール

| ツール | パッケージ ID | BOOTH |
|---|---|---|
| FaceMake | `com.summerlab.facemake` | https://summerlab.booth.pm/items/8652677 |

## BOOTH 版（unitypackage）を使っている場合

**どちらか一方で導入してください。**

BOOTH 版を入れたプロジェクトに VCC から追加する場合は、旧フォルダが自動で取り除かれます
（**保存済みのデータは残ります**）。逆の順序 — VCC で入れたあとに `.unitypackage` を読み込む —
は自動では解決できず、型が二重に定義されてコンパイルが通らなくなります。
乗り換えるときは先に片方を消してください。

## リリースのしかた（作者用）

- Release のタグは `<ツール名>-<バージョン>`（例 `facemake-1.1.0`）。1 つのリポジトリで
  全ツールの Release を持つので、タグで分ける。
- `vpm.json` は**必ず zip の Release を公開してから**更新する。逆順にすると、
  更新に気づいた人が存在しないファイルを取りに行く。
- `vpm.json` を書き換えるときは**他のツールのエントリを消さないこと**。
