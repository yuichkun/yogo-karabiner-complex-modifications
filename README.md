# Karabiner-Elements 設定

US配列キーボード向けの多言語入力切替設定。

## 前提条件

- macOS の入力ソースに以下を追加しておく
  - Japanese (日本語)
  - Simplified Chinese (簡体中文 / ITABC)
  - Korean (2-Set Korean / 2벌식)

## インストール

```bash
brew install macism
```

## キーマッピング

| キー | 単押し | 長押し |
|------|--------|--------|
| Left Cmd | 英数 (English) | Cmd |
| Right Cmd | かな (Japanese) | Cmd |
| Left Alt/Option | 簡体中文 (Chinese) | Option |
| Right Alt/Option | 한국어 (Korean) | Option |
| Caps Lock | Left Control | - |
| Right Cmd + h/j/k/l | ←/↓/↑/→ 矢印キー | - |

## セットアップ

`karabiner.json` を `~/.config/karabiner/karabiner.json` に配置する。
Karabiner-Elements が自動で読み込む。

```bash
# このリポジトリが ~/.config/karabiner/assets/complex_modifications にある場合、
# karabiner.json は一つ上の階層にある
ls ~/.config/karabiner/karabiner.json
```

## なぜ中国語/韓国語の切替に macism が必要か

Karabiner の `select_input_source` は内部的に macOS の `TISSelectInputSource()` API を呼ぶが、
このAPIにはCJKV入力ソースに対するバグがある:

- メニューバーのアイコンは正しく切り替わる
- フォーカス中のアプリのIMEには切り替えが反映されない
- アプリを切り替えると反映される

日本語は `japanese_eisuu` / `japanese_kana` という物理キーコード（HIDレベル）で切り替えるためこの問題を回避できるが、
中国語/韓国語には対応する物理キーコードが存在しない。

[macism](https://github.com/laishulu/macism) は `TISSelectInputSource()` 呼び出し後に
一時ウィンドウのフォーカス切替を行うことでこのバグを回避する。

参考: [Karabiner-Elements #1602](https://github.com/pqrs-org/Karabiner-Elements/issues/1602)
