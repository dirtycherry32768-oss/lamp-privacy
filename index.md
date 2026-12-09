# みことばの灯（Lamp）プライバシーポリシー / Privacy Policy

最終更新日 / Last updated: 2026-12-09

対象 / Applies to: iOS 版・Android 版 / iOS and Android versions

---

## 日本語

みことばの灯（以下「本アプリ」）は、聖書をもとに、日々の話・悩み・罪の告白・聖書の質問に答える手伝いをするアプリです。本アプリの開発者（以下「開発者」）は、利用者の情報を集めたり保存したりするサーバーを持っておらず、利用者の情報を受け取ることはありません。アカウント登録もありません。

### 1. 端末の中だけで扱う情報

次の情報は、利用者の端末の中にだけ保存されます。

- **対話の記録**：利用者が書いた文章、本アプリの返事、表示した聖句、選んだモード（自由に・罪の告白・悩み相談・聖書の質問）
- **設定**：表示言語、選んだ聖書の訳、選んだ AI サービスとモデル名、外部 AI への送信に同意したかどうか
- **API キー**：利用者が入力した AI サービスのキー

保存場所と保護：
- **iOS 版**：対話の記録はアプリ専用の領域に、端末がロックされている間は読めない形（Data Protection）で保存します。API キーはキーチェーンに、この端末だけで使える形で保存します。
- **Android 版**：アプリ専用の領域に保存します。API キーは端末の鍵（Android Keystore）で暗号化します。対話の記録・設定・API キーは、Google のバックアップや機種変更時のデータ移行に含めません。
- **iOS 版**の対話の記録は、利用者が端末のバックアップ（iCloud バックアップやパソコンへのバックアップ）をオンにしている場合、Apple の仕組みによって端末のバックアップに含まれることがあります。API キーは含まれません。

命に関わる言葉の確認：
- 文章の中に命に関わる言葉が無いかの確認は、端末の中で行います。この確認のために外部へ送ることはありません。
- 相談窓口の電話番号をタップすると、端末の電話アプリが開くだけです。本アプリが発信したり、情報を送ったりすることはありません。

### 2. 外部の AI サービスに送る情報

利用者が外部 AI への送信に**同意し**、自分の API キーを入れた場合だけ、返事を作るために、設定で選んだ AI サービスに次の情報を直接送ります。開発者のサーバーは経由しません。

- 利用者が書いた文章と、選んだモード
- 同じ対話の中の直近のやり取り（最大 10 件程度）
- 本アプリが聖書データから選んだ聖句の本文

送り先：
- **Google LLC**（Gemini API）— [Google のプライバシーポリシー](https://policies.google.com/privacy)
- **OpenAI, L.L.C.**（OpenAI API）— [OpenAI のプライバシーポリシー](https://openai.com/policies/privacy-policy)

名前・メールアドレス・電話番号・位置情報・端末の識別番号などは送りません。ただし、利用者が文章の中に書いた内容はそのまま送られます。

送った情報の扱いは、各 AI サービスの規約に従います。**Google の Gemini API の無料枠では、送った内容が Google のサービス改善に使われ、人が読むことがあります。** 人に知られたくない内容を書く場合は、Google の有料プランか OpenAI を使うことをおすすめします。

同意は、設定からいつでも取り消せます。取り消すと外部へは送らず、テーマに合う聖句の表示と聖書の通読だけを行います。同意しなくても、これらの機能は使えます。

### 3. 広告・分析・課金

本アプリは広告を表示せず、利用状況の分析ツールも使いません。アプリ内課金もありません。

### 4. 端末の権限

- **iOS 版**：特別な権限は使いません。
- **Android 版**：インターネットへの接続だけを使います。

### 5. 年齢について

本アプリは 13 歳未満の子どもを対象としていません。また、外部の AI サービスには、それぞれ利用できる年齢の条件があります（例：Gemini API は 18 歳以上）。

### 6. 情報の削除

- 設定の「対話の記録をすべて削除」で、端末内の対話の記録を削除できます。会話の一覧から 1 件ずつ削除することもできます。
- API キーは、設定で入力欄を空にすると削除されます。
- アプリを削除すると、端末内のデータも削除されます。
- 外部の AI サービスに送った情報の削除は、各サービスの規約に従います。

### 7. 大切なお知らせ

本アプリは信仰の手助けであり、医療・法律・心の健康の専門家の代わりにはなりません。命の危険がある時は、すぐに緊急の番号や相談窓口に連絡してください。

### 8. このポリシーの変更

このポリシーを変更する場合は、このページと「最終更新日」を更新します。

### 9. お問い合わせ

[dirtycherry32768@gmail.com](mailto:dirtycherry32768@gmail.com)

---

## English

Lamp ("the app") helps you talk about daily life, worries, confession and Bible questions, guided by Scripture. The developer of the app ("the developer") runs no server that collects or stores your information and never receives it. There are no accounts.

### 1. Information kept only on your device

The following is stored only on your device:

- **Conversations**: what you write, the app's replies, the verses shown, and the mode you chose (just talk, confession, worries, Bible question)
- **Settings**: app language, chosen Bible translations, chosen AI service and model name, and whether you consented to sending to an external AI
- **API key**: the AI service key you entered

Storage and protection:
- **iOS**: conversations are stored in the app's private area with Data Protection (unreadable while the device is locked). The API key is stored in the Keychain, usable only on this device.
- **Android**: stored in the app's private area. The API key is encrypted with the device key (Android Keystore). Conversations, settings and the API key are excluded from Google backup and device-to-device transfer.
- On **iOS**, if you turn on device backup (iCloud Backup or backup to a computer), Apple may include conversations in that backup. The API key is not included.

Checking for words about life and safety:
- Checking your text for words that suggest risk to life is done on the device. Nothing is sent for this check.
- Tapping a crisis line number only opens your phone app. The app does not place calls or send any information.

### 2. Information sent to an external AI service

Only if you **consent** to sending to an external AI and enter your own API key, the app sends the following directly to the AI service you chose, to write a reply. It does not pass through any developer server.

- What you wrote and the mode you chose
- Recent messages in the same conversation (up to about 10)
- The text of Bible verses the app selected from its Bible data

Recipients:
- **Google LLC** (Gemini API) — [Google Privacy Policy](https://policies.google.com/privacy)
- **OpenAI, L.L.C.** (OpenAI API) — [OpenAI Privacy Policy](https://openai.com/policies/privacy-policy)

Your name, email, phone number, location and device identifiers are not sent. However, anything you write in your message is sent as written.

Sent information is handled under each AI service's terms. **On the free tier of Google's Gemini API, what you send is used to improve Google's services and may be read by people.** For private matters, we recommend Google's paid plan or OpenAI.

You can withdraw consent at any time in Settings. Then nothing is sent externally, and the app only shows verses by topic and lets you read the Bible. These features work without consent.

### 3. Ads, analytics and purchases

The app shows no ads, uses no analytics tools, and has no in-app purchases.

### 4. Device permissions

- **iOS**: no special permissions.
- **Android**: internet access only.

### 5. Age

The app is not directed to children under 13. External AI services have their own age requirements (for example, the Gemini API requires users to be 18 or older).

### 6. Deleting your data

- "Delete all conversations" in Settings deletes conversations on the device. You can also delete conversations one by one from the list.
- Clearing the API key field in Settings deletes the key.
- Deleting the app deletes its data on the device.
- Deletion of information sent to external AI services follows each service's terms.

### 7. Important notice

The app supports your faith journey. It is not a substitute for medical, legal or mental-health professionals. If a life is in danger, contact emergency services or a crisis line right away.

### 8. Changes to this policy

If this policy changes, this page will be updated along with the "Last updated" date.

### 9. Contact

[dirtycherry32768@gmail.com](mailto:dirtycherry32768@gmail.com)
