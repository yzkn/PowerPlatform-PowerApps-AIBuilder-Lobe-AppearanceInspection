# PowerPlatform-PowerApps-AIBuilder-Lobe-AppearanceInspection

[Lobe.ai](https://www.lobe.ai/) で生成した画像認識モデルを利用する、 Power Apps で実装した外観検査アプリ

撮影または選択した画像を AI で判定し、信頼度が低い場合は人の判定に回します。検査の画像と結果は、Dataverse のテーブルに記録します。

> [!IMPORTANT]
> AI Builder の Lobe の画像分類モデルは、2023 年 1 月に廃止されました。環境によっては、付属のモデルで判定できません。詳しくは「[Lobe の廃止とモデルの作り直し](#lobe-の廃止とモデルの作り直し)」を参照してください。

---

## 構成

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/Lobe2PP_1_1_0_0.zip](Solutions/Lobe2PP_1_1_0_0.zip) | ソリューション (アンマネージド) |
| [Solutions/src](Solutions/src) | ソリューションを展開したソース |
| [Solutions/Lobe2PP_1_0_0_0.zip](Solutions/Lobe2PP_1_0_0_0.zip) | 以前のバージョン |
| [Dataset](Dataset) | 学習に使用した画像。正常 (`Normal`) と異常 (`Defect`) |
| [Models](Models) | Lobe から書き出したモデル (TensorFlow、TensorFlow.js) |
| [Images](Images) | Lobe、AI Builder、Power Apps の操作画面。アプリの画面は 1.0.0.0 のもの |

ソリューション `Lobe2PP` には、次の部品が含まれます。

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| アプリ | `Animals` | 検査、記録の一覧、記録の詳細の 3 画面 |
| テーブル | 検査の記録 (`ya_inspection`) | 画像、AI の判定、信頼度、信頼度の境目、要確認、最終判定、最終判定者、検査者、メモ |
| AI モデル | `Animals` | Lobe で作成した画像分類モデル。分類は `Normal` と `Defect` |
| セキュリティロール | 外観検査 利用者 | テーブル「検査の記録」の作成、参照、更新 |

## 導入

1. [Solutions/Lobe2PP_1_1_0_0.zip](Solutions/Lobe2PP_1_1_0_0.zip) をインポートし、すべてのカスタマイズを公開します。1.0.0.0 を導入済みの環境でも、手順は同じです。
2. アプリの利用者に、アプリを共有し、セキュリティロール「外観検査 利用者」を割り当てます。

## 使い方

1. [画像を選ぶ] を押し、画像を撮影または選択します。選択すると、自動で判定します。
2. 判定の結果を確認します。

    | 表示 | 色 | 条件 |
    | --- | --- | --- |
    | 正常 | 緑 | `Normal` と判定し、信頼度が境目以上 |
    | 異常 | 赤 | `Defect` と判定し、信頼度が境目以上 |
    | 要確認 | 茶 | 信頼度が境目未満、判定に失敗、または登録していない分類 |

3. 必要に応じて、人の判定とメモを入力します。
4. [保存する] を押します。

[記録] を押すと、保存した記録の一覧を表示します。[確認待ち] を選択すると、要確認のうち、人の判定が入力されていない記録だけを表示します。記録を開くと、画像を確認しながら、人の判定を入力または変更できます。

## 設定の変更

信頼度の境目と、分類の表示名は、アプリの `App` の `Formulas` にあります。

| 名前 | 内容 | 既定値 |
| --- | --- | --- |
| `ConfidenceThreshold` | 信頼度の境目 (0 から 1)。これを下回ると要確認にする | `0.8` |
| `JudgeLabels` | モデルの分類の名前 (`Label`)、画面の表示名 (`Caption`)、異常として扱うかどうか (`IsDefect`) | `Normal` は正常、`Defect` は異常 |

境目を変更しても、保存済みの記録は変わりません。検査したときの境目は、記録に残ります。

付属のモデルに記録されている精度は、テスト用の画像で約 37% です。学習に使用した異常の画像が 7 枚と少ないため、実際の検査に使用する場合は、モデルを作り直してください。

## Lobe の廃止とモデルの作り直し

Microsoft は、AI Builder の Lobe の画像分類モデル (プレビュー) を 2023 年 1 月に廃止しました。作成済みのモデルは動作し続ける場合がありますが、サポートの対象外です。Lobe のアプリも、ダウンロードできなくなりました ([Power Platform の重要な変更点](https://learn.microsoft.com/en-us/power-platform/important-changes-coming))。

2026 年 12 月に開発環境で確認したところ、付属のモデルの判定は `ModelNotSupported` というエラーで失敗しました。この場合も、アプリでは「要確認」と表示し、人の判定を記録できます。

### AI Builder の物体検出で作り直す

AI Builder で画像から作成できるカスタムモデルは、物体検出です ([モデルの種類](https://learn.microsoft.com/en-us/ai-builder/model-types))。画像全体を分類する代わりに、異常のある場所を検出します。

1. 学習用の画像を用意します ([画像の要件](https://learn.microsoft.com/en-us/ai-builder/collect-images))。
    - 形式は JPG、PNG、BMP で、1 枚 6 MB までです。縦横とも 256 ピクセル以上にします。
    - 検出する対象ごとに 15 枚以上が必要です。[Dataset/Defect](Dataset/Defect) は 8 枚なので、異常の画像を追加してください。
2. Power Apps の AI ハブで、物体検出のカスタムモデルを作成します。検出する対象の名前を `Defect` とし、画像の中の異常のある場所を枠で囲みます。
3. モデルをトレーニングして公開します。
4. Power Apps Studio でアプリ `Animals` を開き、公開したモデルをデータに追加します。
5. 検査画面 (`InspectScreen`) の `JudgeButton` の `OnSelect` で、AI の呼び出しを次のように変更します。`<モデル名>` は、追加したモデルの名前に置き換えます。

    変更前:

    ```powerfx
    {r: Animals.Predict(InspectPicture.Media).TopClass}
    ```

    変更後:

    ```powerfx
    {r: First(Sort('<モデル名>'.Predict(InspectPicture.Media).Objects, Confidence, SortOrder.Descending))}
    ```

6. 検出の名前が `Defect` と異なる場合は、`JudgeLabels` の `Label` を変更します。
7. 画像で動作を確認し、アプリを保存して公開します。以前のモデル `Animals` は、データから削除できます。

変更後の式では、検出した対象のうち、信頼度が最も高いものを判定の結果にします。何も検出しなかった画像は、正常ではなく「要確認」になります。物体検出のモデルを使用した動作は確認していないため、式は [Power Fx で AI モデルを使用する方法](https://learn.microsoft.com/en-us/ai-builder/powerfx-in-powerapps)も参照して調整してください。

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
