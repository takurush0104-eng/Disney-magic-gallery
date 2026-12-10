# images フォルダ：画像の配置手順と旧パス→新パス対応表

このサイト（site-fixed）のHTMLは、すべてのローカル画像を `images/` フォルダ配下・小文字英数字とハイフンのみのファイル名で参照するよう統一済みです。
元のzipには画像ファイルが含まれていなかったため、現時点では画像は未配置です。下の対応表の「新パス」と同じファイル名で、このフォルダ（site-fixed/images/）に画像を置けば、そのまま表示されます。ダミー画像は入れていません。

## 配置手順

1. 手元の元画像を、対応表の「新パス」のファイル名にリネームする（例：`DSC_5712.JPG` → `dsc-5712.jpg`）
2. リネームしたファイルを、この `images/` フォルダにそのまま入れる
3. HTML側の修正は不要（参照はすべて新パスに書き換え済み）
4. クイズ画像（quiz-*.jpg）のうち、元が `.HEIC` だったものはブラウザで表示できないため、JPGに変換してから配置すること
5. 深度マップ `dsc-0884-depth.png` は `dsc-0884.jpg` と対になるファイル。parallax.html で使用

## 対応表（共通・記事画像）

| 旧パス | 新パス | 用途・備考 |
|---|---|---|
| 09A40773-DA58-4744-A3B0-AE316DF667D9.JPG | images/profile-icon.jpg | プロフィール（サイドバー等）アイコン画像。32箇所で共用 |
| aikon.png | images/icon.png | プロフィールアイコン（別バージョン） |
| DSC_5712.JPG | images/dsc-5712.jpg | indexの記事カード等で共用されている写真 |
| DSC_3555.jpg | images/dsc-3555.jpg | article（パレード撮影設定）のアイキャッチ等 |
| DSC_0884.JPG | images/dsc-0884.jpg | article3（パレード攻略）／parallaxの背景写真等 |
| DSC_0884_depth.png | images/dsc-0884-depth.png | parallax用の深度マップ（dsc-0884.jpgに対応） |
| DSC_6052 2.JPG | images/dsc-6052-2.jpg | showcaseのピックアップ作品 |
| DSC_5996.JPG | images/dsc-5996.jpg | article4（アトラクション攻略）のカード画像（indexのJSデータ） |
| DSC_8544.JPG | images/dsc-8544.jpg | article5（シー散策トリビア）のカード画像（indexのJSデータ） |
| DSC_0944 2.JPG | images/dsc-0944-2.jpg | 『塔の上のラプンツェル』考察ページのヒーロー画像 |
| DSC_5661 2.JPG | images/dsc-5661-2.jpg | 『ズートピア』考察ページのヒーロー画像 |
| 115.jpg / game_img/115.jpg | images/photo-115.jpg | article2のアイキャッチ。実物はハロウィーン衣装のミッキーのクローズアップ（2026-12-10確認）。本人の決定でミッキーのまま使用し、article2側のalt・キャプションを写真に合わせて修正済み |
| inst_img/t1.JPG | images/gallery-t1.jpg | フォトギャラリーの作品1 |
| inst_img/t2.JPG | images/gallery-t2.jpg | フォトギャラリーの作品2 |
| inst_img/t3.JPG | images/gallery-t3.jpg | フォトギャラリーの作品3 |
| inst_img/t7.JPG | images/gallery-t7.jpg | フォトギャラリーの作品4 |

## 対応表（minigame クイズ画像）

minigame.html のJSデータ（imageFolder = "images/" ＋ ファイル名）を統一しました。

| 旧パス（game_img/ 配下） | 新パス | 備考 |
|---|---|---|
| game_img/1.JPG | images/quiz-1.jpg |  |
| game_img/2.jpg | images/quiz-2.jpg |  |
| game_img/3.jpg | images/quiz-3.jpg |  |
| game_img/4.JPG | images/quiz-4.jpg |  |
| game_img/6.jpg | images/quiz-6.jpg |  |
| game_img/10.jpg | images/quiz-10.jpg |  |
| game_img/11.jpg | images/quiz-11.jpg |  |
| game_img/12.JPG | images/quiz-12.jpg |  |
| game_img/13.jpg | images/quiz-13.jpg |  |
| game_img/14.jpg | images/quiz-14.jpg |  |
| game_img/15.jpg | images/quiz-15.jpg |  |
| game_img/17.HEIC | images/quiz-17.jpg | 元HEICのためJPG変換が必要 |
| game_img/18.jpg | images/quiz-18.jpg |  |
| game_img/19.HEIC | images/quiz-19.jpg | 元HEICのためJPG変換が必要 |
| game_img/20.JPG | images/quiz-20.jpg |  |
| game_img/22.JPG | images/quiz-22.jpg |  |
| game_img/23.HEIC | images/quiz-23.jpg | 元HEICのためJPG変換が必要 |
| game_img/25.jpg | images/quiz-25.jpg |  |
| game_img/26.jpg | images/quiz-26.jpg |  |
| game_img/27.jpg | images/quiz-27.jpg |  |
| game_img/29.JPG | images/quiz-29.jpg |  |
| game_img/30.jpg | images/quiz-30.jpg |  |
| game_img/33.jpg | images/quiz-33.jpg |  |
| game_img/34.jpg | images/quiz-34.jpg |  |
| game_img/36.jpg | images/quiz-36.jpg |  |
| game_img/37.HEIC | images/quiz-37.jpg | 元HEICのためJPG変換が必要 |
| game_img/38.HEIC | images/quiz-38.jpg | 元HEICのためJPG変換が必要 |
| game_img/39.HEIC | images/quiz-39.jpg | 元HEICのためJPG変換が必要 |
| game_img/40.jpg | images/quiz-40.jpg |  |
| game_img/42.JPG | images/quiz-42.jpg |  |
| game_img/43.jpg | images/quiz-43.jpg |  |
| game_img/44.jpg | images/quiz-44.jpg |  |
| game_img/46.HEIC | images/quiz-46.jpg | 元HEICのためJPG変換が必要 |
| game_img/47.jpg | images/quiz-47.jpg |  |
| game_img/50.jpg | images/quiz-50.jpg |  |
| game_img/52.HEIC | images/quiz-52.jpg | 元HEICのためJPG変換が必要 |
| game_img/53.jpg | images/quiz-53.jpg |  |
| game_img/54.jpg | images/quiz-54.jpg |  |
| game_img/55.jpg | images/quiz-55.jpg |  |
| game_img/56.HEIC | images/quiz-56.jpg | 元HEICのためJPG変換が必要 |
| game_img/57.JPG | images/quiz-57.jpg |  |
| game_img/60.HEIC | images/quiz-60.jpg | 元HEICのためJPG変換が必要 |
| game_img/61.HEIC | images/quiz-61.jpg | 元HEICのためJPG変換が必要 |
| game_img/63.HEIC | images/quiz-63.jpg | 元HEICのためJPG変換が必要 |
| game_img/64.HEIC | images/quiz-64.jpg | 元HEICのためJPG変換が必要 |
| game_img/65.jpg | images/quiz-65.jpg |  |
| game_img/66.jpg | images/quiz-66.jpg |  |
| game_img/71.JPG | images/quiz-71.jpg |  |

クイズ画像は全48件です。

## トップページのカード用に追加した画像（2026-12-10）

| 元ファイル | 配置名 | 内容・用途 |
|---|---|---|
| image-intake-20261210/raw/92.jpg | images/card-woody.jpg | ウッディとブルズアイのフロート（下部のゲストを避けてクロップ）。index の article9 カード |
| image-intake-20261210/raw/193.jpg | images/card-haunted-night.jpg | 夜のホーンテッドマンション「ホリデーナイトメアー」。index の article8 カード |
| image-intake-20261210/raw/156.jpg | images/card-crush-nemo.jpg | クラッシュとニモのフロート（右側の観客を避けてクロップ）。index の診断JS（article5） |
| image-intake2-20261210/raw/DSC_5770.JPG | images/card-rapunzel-tower.jpg | 塔のそばのラプンツェル全身。index の診断JS（article7） |

いずれも最大幅1200px・JPEG品質80に変換。

## 記事内Unsplash差し替えで追加した画像（2026-12-10）

| 元ファイル | 配置名 | 内容・用途 |
|---|---|---|
| image-intake-20261210/raw/169.jpg | images/article5-hero.jpg | ファンタジースプリングスの光る魔法の扉。article5 アイキャッチ／parade の article5 カード |
| image-intake-20261210/raw/175.jpg | images/article8-hero.jpg | ファンタジーランドのピノキオ噴水像。article8 アイキャッチ |
| image-intake-20261210/raw/104.jpg | images/pooh-hero.jpg | ワールドバザール前で手を振るプーさん。pooh_bgs アイキャッチ |
| image-intake-20261210/raw/196.jpg | images/in-parade-2.jpg | ハニーハントのキューラインで寝そべるプーのぬいぐるみ。parade のプー記事カード |
| image-intake-20261210/raw/122.jpg | images/in-couple-photo-2.jpg | ステラ・ルーのぬいぐるみ。couple_photo のグッズ文脈 |
| image-intake-20261210/raw/163.jpg | images/in-food-top-3.jpg | ヴァネロペのスイーツデコレーション。food_top の食べ歩きマップカード |
| image-intake-20261210/raw/197.jpg | images/in-queen-of-heart-1.jpg | クイーン・オブ・ハートのバンケットホールのトランプ兵。couple_rest_land／map |
| image-intake-20261210/raw/168.jpg | images/in-restaurant-5.jpg | ロストリバーデルタのミゲル像。restaurant のミゲルズ店舗カード |
| image-intake-20261210/raw/135.jpg | images/in-restaurant-10.jpg | フリン・ライダーの指名手配ポスター。restaurant のスナグリーダックリング店舗カード |
| image-intake2-20261210/raw/DSC_3638.jpg | images/in-couple-photo-land-2.jpg | ハロウィーン衣装のチップとデール。couple_photo_land のコーデ文脈 |

いずれも最大幅1600px・JPEG品質80に変換。詳細は `Unsplash差し替えレポート_20261210.md` 参照。

## レンズ使い分けガイド用に追加した画像（2026-12-10）

| 元ファイル | 配置名 | 内容・用途 |
|---|---|---|
| image-intake-20261210/raw/50.jpg | images/lens-guide-hero.jpg | ハロウィーン衣装のミニーの望遠クローズアップ（横長にクロップ）。lens_guide.html のアイキャッチ／parade.html のカード |

最大幅1600px・JPEG品質80に変換。

## N3 花火・夜景テクニック用に追加した画像（2026-12-10）

| 元ファイル | 配置名 | 内容・用途 |
|---|---|---|
| images/gallery-t1.jpg（元は image-intake2-20261210/raw/t1.JPG） | images/fireworks-night-hero.jpg | 夜のパレードで踊るベルと野獣を横長にクロップ。fireworks_night.html のアイキャッチ／parade.html のカード |
