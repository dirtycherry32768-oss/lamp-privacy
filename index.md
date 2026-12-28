# みことばの灯（Lamp）プライバシーポリシー / Privacy Policy

最終更新日 / Last updated: 2026-12-27

対象 / Applies to: iOS 版・Android 版 / iOS and Android versions

---

## 日本語

みことばの灯（以下「本アプリ」）は、聖書をもとに、日々の話・悩み・罪の告白・聖書の質問に答える手伝いをするアプリです。本アプリの開発者（以下「開発者」）は、利用者の情報を集めたり保存したりするサーバーを持っていません。利用者が「報告」ボタンで送った場合（第 4 項）を除き、開発者が利用者の情報を受け取ることはありません。アカウント登録もありません。

### 1. 端末の中だけで扱う情報

次の情報は、利用者の端末の中にだけ保存されます。

- **対話の記録**：利用者が書いた文章、本アプリの返事、表示した聖句、選んだモード（自由に・罪の告白・悩み相談・聖書の質問）
- **設定**：表示言語、選んだ聖書の訳、選んだ AI サービスとモデル名、外部 AI への送信に同意したかどうか、読み上げの設定、通知の時刻
- **保存した聖句**：利用者がしおりを付けた聖句
- **API キー**：利用者が入力した AI サービスのキー

保存場所と保護：
- **iOS 版**：対話の記録はアプリ専用の領域に、端末がロックされている間は読めない形（Data Protection）で保存します。API キーはキーチェーンに、この端末だけで使える形で保存します。
- **Android 版**：アプリ専用の領域に保存します。API キーは端末の鍵（Android Keystore）で暗号化します。対話の記録・設定・API キーは、Google のバックアップや機種変更時のデータ移行に含めません。
- **iOS 版**の対話の記録は、利用者が端末のバックアップ（iCloud バックアップやパソコンへのバックアップ）をオンにしている場合、Apple の仕組みによって端末のバックアップに含まれることがあります。API キーは含まれません。

命に関わる言葉の確認：
- 文章の中に命に関わる言葉が無いかの確認は、端末の中で行います。この確認のために外部へ送ることはありません。
- 相談窓口の電話番号をタップすると、端末の電話アプリが開くだけです。本アプリが発信したり、情報を送ったりすることはありません。

端末の中の AI（簡易モード）：
- 外部の AI を使えない時（API キーが無い・同意していない・通信できない時など）、対応する端末では、端末に組み込まれた AI（iOS 版は Apple Intelligence、Android 版は Gemini Nano）で返事を作ります。この時、対話の内容は端末の外に送りません。

端末の中の AI の声：
- 「端末の中の AI の声」を選ぶと、初回に音声のデータ（約 130MB）を GitHub からダウンロードします。この時に送られるのは、ダウンロードに必要な通常の通信の情報（IP アドレスなど）だけで、対話の内容は送りません。読み上げは端末の中で行います。

### 2. 外部の AI サービスに送る情報

利用者が外部 AI への送信に**同意し**、自分の API キーを入れた場合だけ、返事を作るために、設定で選んだ AI サービスに次の情報を直接送ります。開発者のサーバーは経由しません。

- 利用者が書いた文章と、選んだモード
- 同じ対話の中の直近のやり取り（最大 10 件程度）
- 本アプリが聖書データから選んだ聖句の本文
- 読み上げの声に「AI の声」を選んだ場合は、読み上げる文章

送り先：
- **Google LLC**（Gemini API）— [Google のプライバシーポリシー](https://policies.google.com/privacy)
- **OpenAI, L.L.C.**（OpenAI API）— [OpenAI のプライバシーポリシー](https://openai.com/policies/privacy-policy)

名前・メールアドレス・電話番号・位置情報・端末の識別番号などは送りません。ただし、利用者が文章の中に書いた内容はそのまま送られます。

送った情報の扱いは、各 AI サービスの規約に従います。**Google の Gemini API の無料枠では、送った内容が Google のサービス改善に使われ、人が読むことがあります。** 人に知られたくない内容を書く場合は、Google の有料プランか OpenAI を使うことをおすすめします。

同意は、設定からいつでも取り消せます。取り消すと外部へは送らず、端末の中の AI（対応端末のみ）か、テーマに合う聖句の表示でお応えします。同意しなくても、聖書の通読などの機能は使えます。

### 3. 広告・分析・課金

本アプリは広告を表示せず、利用状況の分析ツールも使いません。

開発者を応援するためのチップ（アプリ内課金）を受け付けています。支払いは iOS 版では Apple、Android 版では Google が処理し、開発者が利用者の支払い情報（カード番号など）を受け取ることはありません。

### 4. AI の返事の報告

AI の返事が不適切・誤り・危険だと感じた時に、返事の下の「報告」ボタンから開発者に知らせることができます。**利用者が報告を送った時だけ**、次の情報を Google フォーム（Google LLC）を通して開発者に送ります。

- 選んだ理由と、書いた場合はコメント
- 報告した返事の文章（添えた聖句の名前・祈りのことばを含む）
- 「直前の自分の発言も一緒に送る」にチェックした場合だけ、その発言
- 表示言語、アプリの種類（iOS／Android）とバージョン

名前・メールアドレス・端末の識別番号などは送りません。ただし、コメントや直前の発言に書いた内容はそのまま送られます。

報告は、返事の確認と本アプリの改善のためだけに使い、開発者の Google アカウントのフォームに保存します。通信できずに送れなかった報告は端末に一時的に残し、送れた時点で端末から消します。送った報告の削除を希望する場合は、送った日時をそえて下のお問い合わせ先にご連絡ください。

### 5. 端末の権限

- **iOS 版**：「今日のみことば」の通知をオンにした時だけ、通知の許可をお願いします。
- **Android 版**：インターネットへの接続を使います。「今日のみことば」の通知をオンにした時だけ通知の許可をお願いし、端末を再起動した後も通知を続けるための権限を使います。

### 6. 年齢について

本アプリは 13 歳未満の子どもを対象としていません。また、外部の AI サービスには、それぞれ利用できる年齢の条件があります（例：Gemini API は 18 歳以上）。

### 7. 情報の削除

- 設定の「対話の記録をすべて削除」で、端末内の対話の記録を削除できます。会話の一覧から 1 件ずつ削除することもできます。
- API キーは、設定で入力欄を空にすると削除されます。
- アプリを削除すると、端末内のデータも削除されます。
- 外部の AI サービスに送った情報の削除は、各サービスの規約に従います。
- 送った報告の削除は、お問い合わせ先で受け付けます。

### 8. 大切なお知らせ

本アプリは信仰の手助けであり、医療・法律・心の健康の専門家の代わりにはなりません。命の危険がある時は、すぐに緊急の番号や相談窓口に連絡してください。

### 9. このポリシーの変更

このポリシーを変更する場合は、このページと「最終更新日」を更新します。

### 10. お問い合わせ

[dirtycherry32768@gmail.com](mailto:dirtycherry32768@gmail.com)

---

## English

Lamp ("the app") helps you talk about daily life, worries, confession and Bible questions, guided by Scripture. The developer of the app ("the developer") runs no server that collects or stores your information. The developer never receives your information, except when you send a report with the "Report" button (section 4). There are no accounts.

### 1. Information kept only on your device

The following is stored only on your device:

- **Conversations**: what you write, the app's replies, the verses shown, and the mode you chose (just talk, confession, worries, Bible question)
- **Settings**: app language, chosen Bible translations, chosen AI service and model name, whether you consented to sending to an external AI, read-aloud settings, and notification time
- **Saved verses**: verses you bookmarked
- **API key**: the AI service key you entered

Storage and protection:
- **iOS**: conversations are stored in the app's private area with Data Protection (unreadable while the device is locked). The API key is stored in the Keychain, usable only on this device.
- **Android**: stored in the app's private area. The API key is encrypted with the device key (Android Keystore). Conversations, settings and the API key are excluded from Google backup and device-to-device transfer.
- On **iOS**, if you turn on device backup (iCloud Backup or backup to a computer), Apple may include conversations in that backup. The API key is not included.

Checking for words about life and safety:
- Checking your text for words that suggest risk to life is done on the device. Nothing is sent for this check.
- Tapping a crisis line number only opens your phone app. The app does not place calls or send any information.

On-device AI (simple mode):
- When an external AI can't be used (no API key, no consent, or no connection), supported devices write replies with the AI built into the device (Apple Intelligence on iOS, Gemini Nano on Android). Your conversation does not leave the device.

On-device AI voice:
- If you choose the on-device AI voice, a speech data file (about 130 MB) is downloaded once from GitHub. Only the usual connection information needed for a download (such as your IP address) is sent; your conversations are not. Reading aloud happens on the device.

### 2. Information sent to an external AI service

Only if you **consent** to sending to an external AI and enter your own API key, the app sends the following directly to the AI service you chose, to write a reply. It does not pass through any developer server.

- What you wrote and the mode you chose
- Recent messages in the same conversation (up to about 10)
- The text of Bible verses the app selected from its Bible data
- If you choose the "AI voice" for reading aloud, the text to be read

Recipients:
- **Google LLC** (Gemini API) — [Google Privacy Policy](https://policies.google.com/privacy)
- **OpenAI, L.L.C.** (OpenAI API) — [OpenAI Privacy Policy](https://openai.com/policies/privacy-policy)

Your name, email, phone number, location and device identifiers are not sent. However, anything you write in your message is sent as written.

Sent information is handled under each AI service's terms. **On the free tier of Google's Gemini API, what you send is used to improve Google's services and may be read by people.** For private matters, we recommend Google's paid plan or OpenAI.

You can withdraw consent at any time in Settings. Then nothing is sent externally, and the app replies with the on-device AI (supported devices only) or shows verses by topic. Bible reading and other features work without consent.

### 3. Ads, analytics and purchases

The app shows no ads and uses no analytics tools.

You can leave a tip to support the developer (in-app purchase). Payment is handled by Apple on iOS and by Google on Android; the developer never receives your payment details (such as card numbers).

### 4. Reporting AI replies

If an AI reply feels inappropriate, wrong or harmful, you can tell the developer with the "Report" button under the reply. **Only when you send a report**, the following is sent to the developer through Google Forms (Google LLC):

- The reason you chose, and your comment if you wrote one
- The text of the reported reply (including the names of attached verses and the prayer)
- Your message just before it, only if you checked "Also send my message just before it"
- App language, platform (iOS/Android) and app version

Your name, email and device identifiers are not sent. However, anything you write in the comment or in your earlier message is sent as written.

Reports are used only to review replies and improve the app, and are stored in a form in the developer's Google account. A report that could not be sent (for example, with no connection) is kept on the device temporarily and removed once sent. To have a report deleted, contact us below with the date and time you sent it.

### 5. Device permissions

- **iOS**: asks for notification permission only when you turn on "Verse of the Day" notifications.
- **Android**: internet access. Asks for notification permission only when you turn on "Verse of the Day" notifications, and uses a permission to keep those notifications after the device restarts.

### 6. Age

The app is not directed to children under 13. External AI services have their own age requirements (for example, the Gemini API requires users to be 18 or older).

### 7. Deleting your data

- "Delete all conversations" in Settings deletes conversations on the device. You can also delete conversations one by one from the list.
- Clearing the API key field in Settings deletes the key.
- Deleting the app deletes its data on the device.
- Deletion of information sent to external AI services follows each service's terms.
- Deletion of reports you sent can be requested at the contact below.

### 8. Important notice

The app supports your faith journey. It is not a substitute for medical, legal or mental-health professionals. If a life is in danger, contact emergency services or a crisis line right away.

### 9. Changes to this policy

If this policy changes, this page will be updated along with the "Last updated" date.

### 10. Contact

[dirtycherry32768@gmail.com](mailto:dirtycherry32768@gmail.com)
