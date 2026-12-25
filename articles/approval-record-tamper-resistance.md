---
title: "サーバが侵害されても「誰が何を承認したか」を偽れない記録は作れるか"
emoji: "🔏"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [passkey, webauthn, security, openid4vp, psd2]
published: false
---

## TL;DR

- 「誰が何を承認したか」を、サーバが攻撃者に侵害されても偽れない形で残したい。
- 監査ログだけを残す案では足りない。ログを書くのはサーバなので、侵害されたサーバは、最初から偽の記録を書くことができる。
- 利用者のパスキーの秘密鍵で操作の中身に署名し、その署名を残しても、まだ足りない。攻撃者が自分の公開鍵を利用者のものとして登録するか、利用者に別の画面を見せて、意図しない操作に署名させれば、正しく検証できる偽の記録を作れる。
- 前者には、操作のたびに、パスキーの代わりに身分証の秘密鍵で署名するのがもっとも単純な対策になる。ただし、手間が増えやすい。そこで、本人確認はパスキーの公開鍵を登録するときだけにして、本人確認の証拠に公開鍵のハッシュを含めることで、両者を紐づける。
- 後者には、署名する内容の表示と組み立てを、サーバから独立した承認画面に任せることで対抗する。
- それでも、本人の秘密鍵や端末を攻撃者に使われる場合は残る。PSD2 も、技術的な要件でリスクを下げたうえで、残りを責任の配分で引き受けている。

## この記事について

こんばんは。[@task4233](https://x.com/task4233)です。

突然ですが、送金の承認、権限の付与、契約の締結のような重要な操作では、後から「誰が何を承認したか」を説明できる必要があります。多くのサービスでは、この監査ログをイミュータブルなデータとして DB に保存しているはずです。しかし、サーバ自体が攻撃者に侵害された場合、その記録は信じて良いのでしょうか？

本記事では、「サーバが完全に侵害されても、誰が何を承認したかを偽れない記録は作れるか」という問いを、思考実験として順に詰めていきます。もっとも単純な案から始めて、破られるたびに対策を 1 つずつ足していきます。流れは次の通りです。

1. 監査ログだけを残す
2. 監査ログは改ざんされうるので、パスキーの秘密鍵で操作に署名し、その署名を残す
3. 攻撃者が自分の公開鍵を登録できてしまうので、公開鍵を本人確認と紐づける
4. 利用者をだまして署名させられるので、署名する内容をサーバから独立した承認画面で表示する
5. 運用に必要なことと、それでも残る課題を整理する

最後に、決済の分野で同じ問題を扱っている EU の [PSD2](https://eur-lex.europa.eu/eli/dir/2015/2366/oj) が、残った課題をどう引き受けているかを見ます。

想定している読者は、認証・認可やパスキーの基礎を理解しているエンジニアです。

また、本記事の内容は、特定の企業やサービスの見解を示すものではありません。内容は 2026 年 12 月時点の情報にもとづきます。英文の引用に付けた「（訳）」は、公式の訳ではなく、参考訳です。

## 0. 解決したい課題

とある送金サービスを例に考えてみます。ある日、利用者の Alice が、Bob への 10 万円の送金を承認しました。後日、Alice が「そんな送金は承認していない」と申し出たとします。このとき、サービスは「確かに Alice が、この宛先とこの金額で承認した」と示せるでしょうか。逆に、本当に Alice が承認していないなら、そのことが分かるでしょうか。

本記事では、攻撃者を次のように想定します。

- **攻撃者ができること**: 外部から侵入し、サーバのコードを書き換え、データベースと、サーバが持つ鍵や権限を使える
- **攻撃者の手が届かないもの**: サーバとは別の権限で管理されるもの。たとえば、ログの保管先（1 章）、身分証の発行者（3 章）、外部に置いた履歴（5 章）
- **利用者の端末**: 5 章までは、利用者の端末は安全で、パスキーの秘密鍵を使えるのは本人だけだとする。この前提は 6 章で外す

サーバの運用者自身が不正をする場合は、7.6 節で触れます。

## 1. 案 1: 監査ログだけを残す

もっとも単純な案は、操作のたびに監査ログを 1 行残すことです。

```json
{
  "user": "alice",
  "action": "transfer",
  "to": "bob",
  "amount": 100000,
  "currency": "JPY",
  "at": "2026-12-24T10:00:00+09:00"
}
```

通常の運用では、これで十分に役立ちます。しかし、サーバが攻撃者に侵害されると、次の 2 つの攻撃ができます。

- **攻撃 1.1（後から書き換える）**: Alice が承認した送金の宛先を、Bob から攻撃者に書き換える。あるいは、行ごと消す
- **攻撃 1.2（最初から偽の記録を書く）**: Alice が承認していない送金を、「Alice が承認した」として記録する

攻撃 1.1 は、保存の仕方で防げます。たとえば、ログをすぐに別の権限で管理されたストレージへ送り、一定期間は削除も上書きもできない設定で保管します[^object-lock]。こうすれば、サーバを侵害した攻撃者も、保管先の権限を持たない限り、送信済みのログを書き換えたり消したりできません。

しかし、攻撃 1.2 は防げません。なぜなら、イミュータブルなストレージが守るのは「書かれた後に変わっていないこと」であって、「書かれた内容が本当であること」ではないからです。したがって、サーバを信用できない状況でも頼れる記録にするには、サーバには作れない証拠を Alice 自身に残してもらう必要があります。

## 2. 案 2: パスキーの秘密鍵で操作に署名し、その署名を残す

### 2.1 操作の中身に署名する

そこで、送金を承認するときに、Alice のパスキーの秘密鍵で操作の中身に署名し、その署名を監査ログと一緒に残してはどうでしょうか。以降、この署名を**操作の署名**と呼びます。

$$
\begin{aligned}
op &= (\mathit{service},\ \mathit{user},\ \mathit{action},\ \mathit{to},\ \mathit{amount},\ \mathit{currency},\ \mathit{at},\ r) \\[4pt]
\sigma_{\mathrm{op}} &\leftarrow \mathsf{Sign}(\textcolor{#c62828}{sk_A},\ \textcolor{#1565c0}{H(op)})
\end{aligned}
$$

記号の意味は次の通りです。式の赤は署名に使う秘密鍵、青は署名の対象を表します。以降の式でも、同じ記号と色を使います。

- $(pk_A, sk_A)$: Alice のパスキーの公開鍵と秘密鍵
- $\sigma_{\mathrm{op}}$: 操作の署名
- $\mathit{service}$: サービスの識別子。別のサービス向けの署名を流用されないために入れる
- $r$: 操作ごとの乱数
- $H$: 暗号学的ハッシュ関数（SHA-256 など）

`H(op)` は、操作の中身 `op` のハッシュです。パスキーの秘密鍵は Alice の側にあり、サーバは公開鍵しか持ちません。そのため、サーバを侵害しても、サーバだけで Alice の署名を作ることはできません。

`op` は、署名したときのバイト列をそのまま残します。後から確かめる人は、そのバイト列からハッシュを計算し、その後で中身を読みます。項目ごとに保存して組み立て直すと、キーの順序や空白の違いでハッシュが変わり、正しい記録でも検証に失敗するからです。書式は、解釈が 1 通りに決まるもの（[RFC 8785](https://www.rfc-editor.org/rfc/rfc8785.html) の JSON Canonicalization Scheme など）にします。

:::message
ここで、パスキーについて前提を置きます。パスキーには、秘密鍵が 1 つの端末から出ない**デバイス固定パスキー**と、秘密鍵が複数の端末に同期される**同期パスキー**があります。5 章までは、**Alice が使うのはデバイス固定パスキーで、秘密鍵は端末の外に出ない**とします。同期パスキーの場合に何が変わるかは、6.2 節で扱います。
:::

WebAuthn では、サーバが渡す [`challenge`](https://www.w3.org/TR/webauthn-3/#dom-publickeycredentialrequestoptions-challenge) を `H(op)` にすると、これを実現できます[^challenge]。認証器が署名するのは [`authenticatorData`](https://www.w3.org/TR/webauthn-3/#authenticator-data) と、[`clientDataJSON`](https://www.w3.org/TR/webauthn-3/#dom-authenticatorresponse-clientdatajson) のハッシュをつなげたもので、`clientDataJSON` の中に `challenge` が入っているからです[^webauthn]。そのため、後から検証できるようにするには、署名の値だけでなく、`authenticatorData` と `clientDataJSON` も残す必要があるはずです。以降、「操作の署名」はこの 2 つを含むものとします。

後から記録を確かめるときは、残っている `op` から `H(op)` を計算し直して `challenge` と比べ、署名を Alice のパスキーの公開鍵で検証します。WebAuthn の仕様が定める検証の手順も、確かめる人が自分で行います。`clientDataJSON` の `type` と `origin`、`authenticatorData` の RP ID のハッシュ、利用者の確認を示すフラグ（UP と UV）です[^webauthn-verify]。検証に成功することを、次のように $\mathsf{accept}$ と書きます。

$$
\mathsf{Verify}(pk_A,\ \textcolor{#1565c0}{H(op)},\ \sigma_{\mathrm{op}}) = \mathsf{accept}
$$

登録済みのパスキーで送金を承認し、後から記録を確かめるまでの流れは、次の通りです。

```mermaid
%%{init: {"sequence": {"actorMargin": 20, "diagramMarginX": 5, "width": 140}}}%%
sequenceDiagram
    autonumber
    participant A as Alice の端末<br/>（パスキーの秘密鍵）
    participant S as サーバと監査ログ<br/>（パスキーの公開鍵）
    participant R as 記録を確かめる人

    A->>S: 送金を依頼
    S->>S: op を作る（乱数を含む）
    S->>A: op と challenge = H(op)
    A->>A: Alice が内容を見て承認
    A->>A: パスキーの秘密鍵で署名
    A->>S: 操作の署名
    S->>S: 公開鍵で署名を検証
    S->>S: op と操作の署名を記録

    Note over S,R: 後日、記録を確かめるとき
    R->>S: 記録と公開鍵を要求
    S->>R: op、操作の署名、公開鍵
    R->>R: H(op) を再計算し<br/>署名を検証
```

### 2.2 サーバだけでは、偽の記録を作れなくなる

案 1 で挙げた攻撃を、もう一度見てみましょう。

- **攻撃 1.1（後から書き換える）**: 宛先を書き換えると `H(op)` が変わり、署名の検証に失敗します。行ごと消す攻撃は、署名では防げません。案 1 の保管と組み合わせれば、保管先に届いた記録が消えないことは守れます。ただし、記録を確かめる人に何を見せるかはサーバが選べるので、見せられた記録が全部かどうかは確かめられません。これは 5.2 節で扱います
- **攻撃 1.2（最初から偽の記録を書く）**: サーバだけでは Alice の署名を作れないので、偽の行を書くだけでは検証に通りません

ただし、これで十分ではありません。攻撃者には、検証に通る署名を手に入れる方法が 2 つ残っています。自分の秘密鍵で署名するか、Alice に署名させるかです。

### 2.3 攻撃 2.1: 攻撃者が自分の公開鍵を登録する

署名を検証するには、Alice のパスキーの公開鍵が必要です。それなら、攻撃者自身が Alice のアカウントに攻撃者自身のパスキーを登録すれば、もちろん Alice の操作として記録が残るはずです。

1. 攻撃者は、自分の端末で新しいパスキーを作る
2. 侵害したサーバで、その公開鍵を **Alice の公開鍵として**登録する
3. 自分のパスキーの秘密鍵で、偽の送金に署名する
4. 後から記録を確かめると、「Alice の公開鍵」で署名を検証でき、正しい承認に見える

```mermaid
%%{init: {"sequence": {"actorMargin": 20, "diagramMarginX": 5, "width": 140}}}%%
sequenceDiagram
    autonumber
    participant X as 攻撃者の端末<br/>（攻撃者の秘密鍵）
    participant S as 侵害されたサーバ<br/>と監査ログ
    participant R as 記録を確かめる人

    X->>S: 攻撃者の公開鍵
    S->>S: Alice の公開鍵として登録
    X->>X: 偽の op に署名
    X->>S: 偽の op と操作の署名
    S->>S: 「Alice が承認した」と記録

    Note over S,R: 後日、記録を確かめるとき
    R->>S: 記録と公開鍵を要求
    S->>R: 偽の op、操作の署名、<br/>攻撃者の公開鍵
    R->>R: 署名の検証に<br/>成功してしまう
```

「パスキーを登録するときは、ログイン済みかどうかや、追加の認証を確認しているはずだ」と思うかもしれません。外部の攻撃者が正規の画面から登録しようとする場合は、その確認が妨げになります。しかし、ここで想定しているのは、サーバが侵害された場合です。**確認を実行するのも、「確認した」と記録するのも、そのサーバ**なので、攻撃者は確認を飛ばして、対応表に公開鍵を直接書き込めるはずです。認証器の種類を証明する attestation も、この攻撃には効きません。攻撃者の認証器も本物だからです[^webauthn-attestation]。


### 2.4 攻撃 2.2: 別の画面を見せて、署名させる

もう 1 つは、Alice 本人に、意図していない操作へ署名させる方法です。Alice が見る画面も、`challenge` も、サーバが送っています。そのため、侵害されたサーバは、画面の表示と署名の対象を食い違わせることができます。

```mermaid
%%{init: {"sequence": {"actorMargin": 20, "diagramMarginX": 5, "width": 140}}}%%
sequenceDiagram
    autonumber
    participant A as Alice の端末<br/>（パスキーの秘密鍵）
    participant S as 侵害されたサーバ<br/>と監査ログ
    participant R as 記録を確かめる人

    A->>S: ログインしようとする
    S->>S: 偽の op を作る<br/>（攻撃者への送金）
    S->>A: ログイン画面と<br/>challenge = H(偽の op)
    A->>A: Alice はログインの<br/>つもりで承認
    A->>A: パスキーの秘密鍵で署名
    A->>S: 偽の op への署名
    S->>S: 「Alice が承認した」と記録

    Note over S,R: 後日、記録を確かめるとき
    R->>S: 記録と公開鍵を要求
    S->>R: 偽の op、操作の署名、<br/>Alice の公開鍵
    R->>R: 署名の検証に<br/>成功してしまう
```

この攻撃では、Alice の端末は侵害されていませんし、秘密鍵も盗まれていません。使われるのも、正規のドメインと正規のパスキーです。それでも成立するのは、WebAuthn の認証器が、署名の対象の内容を利用者に表示しないからです。

WebAuthn は、正規のサイトのコードが信頼できることを前提にしています。仕様も、そのオリジンで悪意のあるコードが動いた場合について、次のように書いています[^webauthn-inject]。

> Any malicious code executing on an origin within the scope of a Relying Party’s public key credentials has the potential to invalidate any and all security guarantees WebAuthn may provide.
>
> （訳）Relying Party の公開鍵クレデンシャルのスコープ内にあるオリジンで悪意のあるコードが実行されると、WebAuthn が提供しうるセキュリティ上の保証は、そのいずれも、またすべてが無効になるおそれがある。

つまり、案 2 で偽れなくなるのは「Alice の秘密鍵が、この値に署名した」ことまでです。「Alice が、この内容だと分かって承認した」ことは、まだサーバの主張にすぎません。

攻撃 2.1 には案 3 で、攻撃 2.2 には案 4 で対処します。

## 3. 案 3: パスキーの公開鍵を本人確認と紐づける

### 3.1 身分証の秘密鍵で、操作に直接署名する

サーバ内部のデータ改ざんを想定すると、公開鍵が本人のものであると保証するための仕組みが必要です。そこで候補になるのが、本人確認です。もっとも単純なのは、重要な操作のたびに、パスキーの代わりに**身分証の秘密鍵**で署名する方法です。

身分証の秘密鍵とは、マイナンバーカード（[JPKI](https://www.jpki.go.jp/) の署名用電子証明書）の IC チップに入っている秘密鍵や、[Digital Identity Wallet](https://www.digital.go.jp/policies/trust)（身元や資格の証明を保存し、提示するアプリ。以下、ウォレット）が署名に使う秘密鍵のことです[^wallet-key]。対になる公開鍵は、国などの発行者が、本人の属性と結びつけて証明しています。

$$
\sigma_{\mathrm{op}} \leftarrow \mathsf{Sign}(\textcolor{#c62828}{sk_A^{\mathrm{id}}},\ \textcolor{#1565c0}{H(op)})
$$

- $(pk_A^{\mathrm{id}}, sk_A^{\mathrm{id}})$: Alice の身分証の公開鍵と秘密鍵

この方式なら、公開鍵が Alice のものであることを、サーバの対応表ではなく、発行者の証明で確かめられます。攻撃者がサーバの対応表を書き換えても、攻撃者の公開鍵を Alice のものだとする発行者の証明は手に入らないので、攻撃 2.1 は成り立ちません。**「誰が何を承認したか」を示すだけなら、パスキーは要らない**のです。

ただし、毎回カードをかざす方式では、頻度の高い操作には手間がかかります。[Digital Credentials API](https://www.w3.org/TR/digital-credentials/) でウォレットを呼び出せれば、手間はパスキーに近づきますが、執筆時点では、対応するブラウザやウォレットが限られます[^dc-api]。そのため、現時点で多くの利用者に使ってもらうなら、パスキーが現実的な選択肢になります。

### 3.2 パスキーの公開鍵と本人確認を紐づける

パスキーで代用するためには、パスキーの登録時に、パスキーの公開鍵と本人確認を紐づければ良いでしょう。具体的には、本人確認で署名するデータに、パスキーの公開鍵のハッシュを含めます。以降、このハッシュを `h` と書きます。これにより、毎回本人確認をせずとも、パスキーによる署名が残るようになります。

$$
\begin{aligned}
h &= H(pk_A) \\[4pt]
m_{\mathrm{id}} &= (\mathit{purpose},\ \mathit{service},\ \mathit{account},\ h,\ r_{\mathrm{id}},\ t) \\[4pt]
\sigma_{\mathrm{id}} &\leftarrow \mathsf{Sign}(\textcolor{#c62828}{sk_A^{\mathrm{id}}},\ \textcolor{#1565c0}{m_{\mathrm{id}}})
\end{aligned}
$$

- $\sigma_{\mathrm{id}}$: 本人確認の証拠
- $\mathit{purpose}$: 目的（ここでは「パスキーの登録」）
- $\mathit{service}$、$\mathit{account}$: サービスの識別子と、アカウントの識別子
- $r_{\mathrm{id}}$、$t$: 本人確認ごとの乱数と日時

`h` 以外の項目にも意味があります。サービスとアカウントの識別子がないと、別のサービス向けの証拠を流用したり、**攻撃者が自分自身の身分証で正規に作った証拠を、Alice のアカウントのものとして見せたり**できてしまいます。乱数と日時は、古い証拠の使い回しを防ぐためのものです。

パスキーを登録するときの流れは、次の通りです。

```mermaid
%%{init: {"sequence": {"actorMargin": 20, "diagramMarginX": 5, "width": 140}}}%%
sequenceDiagram
    autonumber
    participant A as Alice の端末<br/>（パスキーの秘密鍵）
    participant S as サーバ
    participant W as カードやウォレット<br/>（身分証の秘密鍵）

    A->>A: 新しいパスキーを作る
    A->>S: パスキーの公開鍵
    S->>S: h = H(パスキーの公開鍵)
    S->>W: 目的、アカウント、h などへの<br/>署名を要求
    W->>W: Alice が PIN などで承認
    W->>W: 身分証の<br/>秘密鍵で署名
    W->>S: 本人確認の証拠と<br/>発行者による証明
    S->>S: 証拠を検証し<br/>公開鍵と一緒に保存
```

後から記録を確かめるときは、次の順にたどります。

1. 身分証の公開鍵が、発行者によって、**いま問題になっている本人**（実在の Alice）のものだと証明されている
2. 本人確認の証拠の署名を、その公開鍵で検証できる
3. 証拠の中のサービスとアカウントの識別子が正しく、`h` が、登録されているパスキーの公開鍵のハッシュと一致する
4. 操作の署名を、そのパスキーの公開鍵で検証できる

2 から 4 のうち、署名とハッシュの検証を式で書くと、次のようになります。2 行目は、証拠の中の `h` を、登録されているパスキーの公開鍵から計算し直した値と比べることを表します。

$$
\begin{aligned}
\mathsf{Verify}(pk_A^{\mathrm{id}},\ \textcolor{#1565c0}{m_{\mathrm{id}}},\ \sigma_{\mathrm{id}}) &= \mathsf{accept} \\[4pt]
m_{\mathrm{id}}\ \text{の中の}\ h &= H(pk_A) \\[4pt]
\mathsf{Verify}(pk_A,\ \textcolor{#1565c0}{H(op)},\ \sigma_{\mathrm{op}}) &= \mathsf{accept}
\end{aligned}
$$

攻撃者が自分の公開鍵を登録しても、その公開鍵の `h` を含む本人確認の証拠がないので、3 で失敗するようになります。

検証に使うのは公開鍵だけなので、証拠と公開鍵を一緒に保存しておけば、書き換えられても検証で気づけます。検証のための専用のサーバも要りません[^verify-cert]。以降、記録を受け取り、自分の手元で検証する人を**検証者**と呼びます。

ただし、検証者は次の 3 つを守る必要があります。

- **侵害されたかもしれないサーバに、検証を任せない**: そのサーバは、検証に失敗しても「成功した」と答えられる。そのサーバが配る検証用のプログラムも同じ
- **信頼の起点を、そのサーバ以外から手に入れる**: 発行者の公開鍵、サービスの識別子、RP ID とオリジン、認める署名の種類などの検証の規則。そのサーバから受け取ると、偽の発行者を使って、証拠ごと差し替えられるおそれがある
- **アカウントと実在の人の対応を、そのサーバに聞かない**: 攻撃者が自分の身分証で正規に作った証拠は、署名としては正しい。「このアカウントは誰のものか」は、契約書や名簿など、サーバの外の記録で確かめる

2 つの方式を比べると、次のようになります。パスキーを使うのは、証拠を強くするためではなく、繰り返し使いやすくするためです。

| | 毎回、身分証の秘密鍵で署名 | 登録のときに紐づけ、署名はパスキー |
| --- | --- | --- |
| 仕組み | `h` も紐づけも要らない | 紐づけ、追加、失効の管理が要る |
| 利用者の手間 | カードなら毎回かざす。ウォレットなら、対応環境ではパスキーに近い | 画面ロックの解除と同じ操作で済む |
| 個人情報 | 証明書や開示する項目によっては、操作のたびに渡る | 渡すのは紐づけのときだけ |
| 使える条件 | 利用者が身分証の秘密鍵を持っている | 持っていなくても、事業者の署名で紐づけられる（3.3 節） |

どちらを取るかは、サービスの形態によります。なお、どちらを選んでも、攻撃 2.2（別の画面を見せて、署名させる）は残ります。これは案 4 で対処します。

### 3.3 h をどこに入れるか

`h` を入れる場所は、本人確認の方式によって変わります。

| 本人確認の方式 | h を入れる場所 | 条件 |
| --- | --- | --- |
| JPKI などの電子署名 | 署名の対象の文面 | 署名の対象をサービス側が決められる |
| ウォレット（[OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html)） | `transaction_data` | ウォレットが、その型の `transaction_data` に対応している |
| 書類の写真と自撮りの照合など | 本人確認の事業者が署名した結果 | 署名の範囲に、任意の値か公開鍵を含められる |

ウォレットの場合は、`transaction_data` を使い、「パスキーをアカウントに登録すること」を、利用者が承認する操作として渡します。たとえば `urn:example:passkey-binding:1` という型を定義し、その中に `h` を入れます。ウォレットは、受け取った内容のハッシュを含むデータに署名して返します。

:::details OpenID4VP の transaction_data とは
OpenID4VP 1.0 の [`transaction_data`](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#section-5.1-2.7) は、利用者に承認を求める取引の詳細を、型つきで渡すためのパラメータです[^oid4vp-td]。

> Non-empty array of strings, where each string is a base64url-encoded JSON object that contains a typed parameter set with details about the transaction that the Verifier is requesting the End-User to authorize.
>
> （訳）空でない文字列の配列。各文字列は base64url でエンコードされた JSON オブジェクトであり、Verifier が End-User に承認を求めている取引の詳細を、型つきのパラメータの組として含む。

[SD-JWT VC](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/) の場合、仕様が示すプロファイルでは、受け取った文字列のハッシュをウォレットが [Key Binding JWT](https://www.rfc-editor.org/rfc/rfc9901.html#name-key-binding-jwt) の `transaction_data_hashes` に入れて返します。

> A non-empty array of strings where each element is a base64url-encoded hash. Each of these hashes is calculated using a hash function over the string received in the transaction_data request parameter
>
> （訳）空でない文字列の配列。各要素は base64url でエンコードされたハッシュである。それぞれのハッシュは、リクエストパラメータ transaction_data で受け取った文字列に対して、ハッシュ関数を用いて計算される

名前に transaction とありますが、決済専用ではありません。仕様は、文書への署名も例に挙げています。

> The transaction data mechanism enables a binding between the user's identification/authentication and the user’s authorization, for example to complete a payment transaction, or to sign specific document(s) using QES (Qualified Electronic Signatures).
>
> （訳）transaction data の仕組みは、利用者の識別・認証と、利用者による承認とを結びつけることを可能にする。たとえば、決済取引を完了するためや、QES（適格電子署名）を使って特定の文書に署名するためである。

型の具体的な値は仕様の範囲外で、利用する側が定義できます。
:::

3 つ目の方式には、利用者の身分証の秘密鍵がありません。代わりに事業者の署名を根拠にするので、事業者を信頼することになります。

### 3.4 攻撃 3.1: 攻撃者の h に、身分証の秘密鍵で署名させる

案 3 で、攻撃 2.1 は防げます。しかし、攻撃 2.2 と同じ手口が、本人確認の側にも使えます。

- Alice が正規の手順でパスキーを登録しているときに、**Alice の `h` の代わりに攻撃者の `h` を渡す**
- Alice が登録をしていないときでも、「本人確認の更新が必要です」のような名目で、攻撃者の `h` に署名させる

ハッシュ値は人が見ても意味が分からないので、Alice は気づかずに署名してしまいます。すると、攻撃者の公開鍵が、正しい本人確認の証拠と結びついてしまいます。

## 4. 案 4: 署名する内容を、サーバから独立した承認画面で表示する

### 4.1 共通する原因

攻撃 2.2 と攻撃 3.1 の原因は同じです。**何に署名するかを利用者に見せる役割と、署名の対象を組み立てる役割を、どちらもサーバに任せている**ことです。そこで、この 2 つの役割を、サーバを侵害しても変えられない画面へ移します。たとえば、スマートフォンのウォレットアプリや、ブラウザ自身が出す確認画面です。以降、これを**独立した承認画面**と呼びます。サーバが送る Web ページの画面は、利用者の端末に表示されていても、これに含みません。

独立した承認画面には、次の 3 つの条件が必要です。

1. サーバから配信されない。サーバを侵害しても、画面を出すプログラムは変えられない
2. 受け取った内容を自分で画面に表示し、**表示したものと同じ内容**から署名の対象を組み立てる
3. その画面で承認された署名だと、検証者が見分けられる

3 つ目がないと、攻撃者は独立した承認画面を使わず、これまで通りの Web ページで署名させられます。

### 4.2 独立した承認画面の候補

| 候補 | 表示する主体 | 注意点 |
| --- | --- | --- |
| ウォレット（OpenID4VP の `transaction_data`） | ウォレット | ウォレットは、知らない型の要求を拒否する[^oid4vp-td]。独自の型を使うには、ウォレットの側が、その型の表示に対応している必要がある |
| [Secure Payment Confirmation（SPC）](https://w3c.github.io/secure-payment-confirmation/)[^spc] | ブラウザ | 決済に限られる。Chrome や Edge では使えるが、Safari と Firefox は未対応 |
| 専用のアプリ | アプリ | 配布と更新を、サーバとは別の権限で管理する必要がある。条件 3 のために、検証者が見分ける手がかり（アプリだけが持つ鍵による署名など）も、別に用意する必要がある |

ウォレットでは、OpenID4VP の `transaction_data` の内容をアプリが表示します[^wallet-example]。

![送金の操作、宛先、金額、通貨、アカウント、有効期限を表示し、Cancel と Share のボタンがあるウォレットの確認画面](/images/approval-record-tamper-resistance/wallet-op-approval.png =280x)
*EUDIW の例。「Data to be signed」の下が `transaction_data` の内容*

ウォレットで承認する場合の流れは、次の通りです。ウォレットが管理する身分証の秘密鍵で `op` に直接署名するので、3.1 節の方式にあたります。この場合、パスキーは必須ではありません。

3.1 節では、手間と対応環境を理由に、この方式を頻度の高い操作には勧めませんでした。それでもここで挙げるのは、執筆時点で、決済以外の操作の内容を表示して署名できる独立した承認画面が、ほかに見当たらないからです。パスキーのままで使えるのは、後で述べる、決済に限った SPC だけです。パスキーと 3.2 節の紐づけを選ぶ場合、決済以外の操作では、専用のアプリを用意しない限り、攻撃 2.2 が残ります。

```mermaid
%%{init: {"sequence": {"actorMargin": 20, "diagramMarginX": 5, "width": 140}}}%%
sequenceDiagram
    autonumber
    participant S as サーバと監査ログ
    participant W as ウォレット<br/>（独立した承認画面と<br/>身分証の秘密鍵）
    participant R as 検証者

    S->>W: 提示の要求<br/>（transaction_data = op）
    W->>W: op の内容を表示し<br/>Alice が PIN などで承認
    W->>W: transaction_data の<br/>ハッシュを含めて署名
    W->>S: 署名と、発行者による証明
    S->>S: op と一緒に保存

    Note over S,R: 後日、記録を確かめるとき
    R->>S: 記録を要求
    S->>R: op、署名、発行者による証明
    R->>R: 発行者による証明と<br/>署名を検証
    R->>R: op から計算したハッシュが<br/>署名の対象と一致
```

決済に限れば、ウォレットを使わず、パスキーのままで承認する方法もあります。SPC では、決済の相手や金額をブラウザが表示し、その内容が `clientDataJSON` の `payment` に入って署名されます。`clientDataJSON` の `type` は、通常の認証では `webauthn.get` ですが、SPC では `payment.get` になります。検証者は `payment.get` の署名だけを送金の承認として認めれば、ログイン画面で取った署名をはじけます。操作の内容は `payment` に入るので、`challenge` は仕様どおり乱数のまま使えます。ただし、`payment` の受取人は、表示用の名前（`payeeName`）とオリジン（`payeeOrigin`）です。口座まで特定するには、名前に口座番号を含めるなどの工夫が要ります。使える環境や実装の方法は、[Chrome の公式ドキュメント](https://developer.chrome.com/docs/payments/secure-payment-confirmation)にまとまっています。

:::details SPC の確認画面と、承認から検証までの流れ

![受取人 example-shop、支払い手段のテスト口座、金額 12,000 円を表示し、Cancel と Verify のボタンがある Chrome の確認画面](/images/approval-record-tamper-resistance/spc-confirmation.png =360x)
*Chrome（macOS）の SPC の確認画面の例。上から順に、受取人、支払い手段、金額*

SPC で送金を承認し、後から記録を確かめるまでの流れは、次の通りです。使うパスキーの公開鍵は、3.2 節の手順で本人確認と紐づけてあるものとします。なお、Android の Chrome では、SPC に使うパスキーが Google パスワードマネージャーで同期されることがあります。その場合に何が変わるかは、6.2 節と 6.3 節で扱います。

```mermaid
%%{init: {"sequence": {"actorMargin": 20, "diagramMarginX": 5, "width": 140}}}%%
sequenceDiagram
    autonumber
    participant S as サーバと監査ログ
    participant B as ブラウザ<br/>（独立した承認画面）
    participant K as 認証器<br/>（パスキーの秘密鍵）
    participant R as 検証者

    S->>B: SPC を呼び出す<br/>（受取人、金額、challenge）
    B->>B: 受取人と金額を表示し<br/>Alice が確認
    B->>K: 表示した内容を payment に<br/>入れて、署名を要求
    K->>K: 画面ロックの解除と同じ<br/>操作のあと、署名
    K->>B: 署名
    B->>S: clientDataJSON と署名
    S->>S: op と一緒に保存

    Note over S,R: 後日、記録を確かめるとき
    R->>S: 記録を要求
    S->>R: op、操作の署名、<br/>パスキーの公開鍵、本人確認の証拠
    R->>R: 署名と、公開鍵の<br/>紐づけを検証
    R->>R: type が payment.get で<br/>受取人と金額が op と一致
```

侵害されたサーバが、SPC に偽の受取人を渡せば、Alice の画面にもその受取人が出ます。画面には本物の受取人を出しておき、記録だけを偽の `op` にすると、`payment` の受取人と金額が、`op` と一致しません。

:::

ウォレットでも SPC でも、サーバの役割は、内容を渡して結果を保存することだけです。表示と、署名の対象の組み立ては、サーバの外で行われます。

パスキーの登録（攻撃 3.1）は、案 4 でも一部しか防げません。`h` は人が読めないので、表示するだけでは足りないからです。パスキーを作る部品（アプリやブラウザ）が、自分で `h` を計算して本人確認の要求まで出せば、正規の登録の途中ですり替える手口は防げます。しかし、侵害されたサーバは、その部品を通さずに、攻撃者の `h` への署名をウォレットに直接要求できます。ウォレットの画面で Alice に見えるのは、「パスキーを登録する」という目的までです。

検証者がこれをはじくには、本人確認の証拠の中に、どの部品が要求したかが分かる値が必要です。たとえば OpenID4VP では、Key Binding JWT の `aud` に、要求した側の識別子が入ります[^oid4vp-aud]。パスキーを作る部品が、サーバとは別の識別子で要求していれば、検証者は `aud` で見分けられます。それでも、Alice がだまされて承認する場合は残るので、5.5 節の通知と待ち時間で補います。

### 4.3 案 4 で変わること

案 4 によって、「Alice は何を見て承認したか」の根拠が、サーバの主張から、独立した承認画面の動作に移ります。信頼が不要になるのではなく、**信頼する相手が、サーバから、承認画面を出すアプリやブラウザに変わる**という点に注意してください。それを動かす端末そのものが侵害されれば、この根拠も崩れます。これは 6 章で扱います。

## 5. 運用に乗せる

案 4 までで骨格はできました。ただし、実際に運用するには、パスキーの登録から失効までの全体と、記録そのものの管理を考える必要があります。

### 5.1 パスキーのライフサイクル: 登録するときは、必ず本人確認をする

ここまでは、パスキーを 1 本登録して使う場面だけを考えてきました。実際には、端末を買い替えたり、なくしたりします。パスキーの一生を通して見ると、次のようになります。

| 段階 | 必要な手続き | 残す証拠 |
| --- | --- | --- |
| 登録 | 本人確認 | `h` を含む本人確認の証拠 |
| 利用 | パスキーで承認 | 操作の署名 |
| 追加（2 台目の端末、機種変更） | **登録と同じ本人確認** | 新しい `h` を含む本人確認の証拠 |
| 失効（紛失、機種変更後の古い端末） | 本人からの依頼 | 失効の記録と、その順序 |
| 再登録（すべてなくした後） | **登録と同じ本人確認** | 新しい `h` を含む本人確認の証拠 |

原則は、**新しい公開鍵が増えるときは、例外なく本人確認をする**ことです。そうすれば、どの公開鍵にも本人確認の証拠が直接付くので、検証者は、3.2 節の手順をどの公開鍵にもそのまま使えます。1 つでも本人確認のない経路があると、攻撃者はそこから自分の公開鍵を登録できます。

追加のたびに本人確認を求めるのが重すぎる場合は、登録済みのパスキーの秘密鍵で、新しいパスキーの公開鍵のハッシュに署名して認める方法もあります。検証者は、2 本目から 1 本目、1 本目から本人確認の証拠へとたどれます。ただし、本人確認より弱くなる点が 2 つあります。

- 1 本目のパスキーを攻撃者に使われると、攻撃者のパスキーも追加されてしまう。その場合は、1 本目が認めたパスキーもまとめて失効させる必要がある
- ログインのつもりの操作で、追加を承認させられるおそれがある。追加の承認も、独立した承認画面で行う必要がある。ただし、公開鍵のハッシュは人が読めないので、攻撃 3.1 と同じ限界がある（4.2 節）

失効は、登録とは逆に、急いで行えることが大切です。端末を盗まれた人に、失効の前に重い手続きを求めると、その間に悪用されるおそれがあります。他人に勝手に失効させられても、失うのは利便性で、偽の承認が作られるわけではありません。そのため、失効の手続きは軽くし、使えるように戻すときに本人確認を求めます。

失効した公開鍵も、消さずに残します。失効より前の承認を検証するために必要だからです。どの承認が失効より前かを判断するには、記録の順序が偽られていないことも必要です。次の節から、これを扱います。

### 5.2 攻撃 4.1: 記録を隠す、人によって見せ分ける

ここからは、記録を管理するサーバの振る舞いを問題にします。案 1 の保管で、保管先に届いた記録そのものは消えません。しかし、検証者に記録を渡すのはサーバです。パスキーを失効させた後で、侵害されたサーバが失効の記録を隠せば、失効していないように見せられます。保管先へ送る前に捨てることもできます。監査人と取引先に、別々の履歴を見せることもできます。1 件ずつの署名は正しいままなので、署名の検証では見つかりません。

防ぐには、登録、失効、操作の署名の履歴を追記だけの形で持ち、**検証者全員が同じ履歴を見ている**ことを確かめられるようにします。

この性質を満たす仕組みとして、すでに使われているのが [Certificate Transparency](https://certificate.transparency.dev/) です。証明書の発行の記録を、追記だけのログ（[Merkle tree](https://www.rfc-editor.org/rfc/rfc9162.html#name-merkle-trees)）に載せ、ログの運用者が木の根のハッシュに署名して公開します[^ct]。誰でもログを監視でき、過去に公開された状態から現在の状態に到達できるか（記録が消されていないか）を検査できます。

> Monitors watch logs to check for correct behavior, for certificates of interest, or for both.
>
> Auditing ensures that the current published state of a log is reachable from previously published states that are known to be good and that the promises made by the log, in the form of SCTs, have been kept.
>
> （訳）モニターは、正しい動作をしているか、関心のある証明書があるか、またはその両方を確認するために、ログを監視する。
>
> （訳）監査は、公開されているログの現在の状態が、正しいと分かっている過去の公開状態から到達可能であること、および、SCT の形でログが行った約束が守られていることを確かめる。

ログの運用者が人によって異なる木を見せた場合は、署名された 2 つの根を突き合わせれば証拠になります。ただし、突き合わせは自動では起きません。RFC 9162 も、その方法は定めていません。

> This technique, known as "gossip", is an active area of research and not defined here.
>
> （訳）「ゴシップ」として知られるこの手法は、活発に研究されている分野であり、ここでは定義しない。

同じ考え方を、利用者と公開鍵の結びつきに当てはめる標準化も進んでいます。IETF の [KEYTRANS ワーキンググループ](https://datatracker.ietf.org/wg/keytrans/about/)は、エンドツーエンド暗号化の通信サービスで、ID と公開鍵の結びつきを検証可能にする標準を作っています[^keytrans]。

> The KEYTRANS working group will develop a standard for providing verifiability for identity-to-public-key bindings in an authentication service for an end-to-end encrypted communication service.
>
> （訳）KEYTRANS ワーキンググループは、エンドツーエンド暗号化された通信サービスの認証サービスにおける、ID と公開鍵の結びつきを検証可能にするための標準を策定する。

ただし、KEYTRANS は、公開鍵の登録を本人が認めたかどうかを判定しません。登録を本人にも見えるようにして、覚えのない登録に気づけるようにする仕組みです。アーキテクチャの文書にも、次のように書かれています[^keytrans-arch]。

> Note that KT does not itself determine whether a new version of a label was authorized by the label's owner.
>
> （訳）KT 自体は、ラベルの新しい版が、そのラベルの所有者によって認可されたものかどうかを判定しないことに注意されたい。

3 章の本人確認は、偽の登録を検証で退けるものです。一方、こちらは、登録や失効の記録を隠せなくするもので、互いに補い合います。

本記事の問題に当てはめると、登録、失効、操作の署名を Merkle tree などに積み、根のハッシュを定期的にサーバの外に置くことになります。置き場所の候補は、検証者や、第三者の証人（witness）です。証人は、受け取った根が、前に受け取った根の続きになっていることを確かめてから署名します。サーバが過去の記録を消したり、人によって違う履歴を見せたりすると、外に置いたハッシュと合わなくなります。防げるのは、外に置いた後の削除と見せ分けまでです。

[RFC 3161](https://www.rfc-editor.org/rfc/rfc3161.html) のタイムスタンプは、その根がいつ存在したかを示せます。しかし、タイムスタンプ局は、渡されたハッシュに時刻を付けるだけで、中身を調べません[^rfc3161]。サーバは、2 つの異なる根にそれぞれタイムスタンプを取り、相手によって見せ分けられます。タイムスタンプだけでは、証人の代わりになりません。

### 5.3 攻撃 4.2: 最初から記録しない

追記だけの履歴でも、**最初から積まれなかった記録**は見つけられません。Alice が失効を依頼したとき、侵害されたサーバは「失効しました」と答えるだけで、履歴には何も積まないことができます。履歴に矛盾はないので、突き合わせても分かりません。

対策は、依頼した本人が、記録されたことをその場で確かめることです。外に置かれた根（証人が署名した根）に対する、履歴に含まれていることの証明（inclusion proof）や、履歴を管理する別の組織が署名した受領証を、承認画面を出すアプリが受け取って検証します。サーバだけが知っている根に対する証明では、足りません。侵害されたサーバは、Alice にだけ見せる木を作って、その証明を返せるからです。受け取れなければ、「失効できていない」と利用者に伝えます。

### 5.4 攻撃 4.3: 時刻を偽る

`op` の中の時刻は、サーバが書いた値です。失効したパスキーの秘密鍵を、攻撃者が使えるとします。盗まれた端末のパスキーなどで、失効は、こうした場合に備える手続きです。このとき攻撃者は、失効する前の時刻を書いて署名し、「失効前の承認」に見せられます。

そこで、登録と失効だけでなく、操作の署名も履歴に積み、サーバの外で時刻を付けます。検証者は、`op` の中の時刻ではなく、**履歴の中での順序**で前後を判断します。失効より後に積まれた署名は、中に書かれた時刻にかかわらず無効とします。

ただし、根を外に置くまでの間の順序は、サーバが決められます。失効の依頼を受けた後でも、まだ外に置いていない区間なら、攻撃者の署名を失効より前に積めます。外に置く間隔が、順序を偽れる時間の幅になります。

### 5.5 早く気づく: 別の経路での通知と待ち時間

ここまでの対策をすり抜けた不正な登録に、早く気づけるようにします。次の 3 つを組み合わせます。

- **監視を別に置く**: サーバとは別の権限で動く仕組みが、履歴に積まれたパスキーの追加を検知する
- **別の経路で知らせる**: 「新しいパスキーが追加されました」という通知を、サーバが止められない経路で利用者に送る。通知先もサーバの外で管理する
- **待ち時間を置く**: 追加したばかりのパスキーによる承認を、一定の時間は有効と認めない

通知先がサーバのデータベースにあると、攻撃者は通知先を先に書き換えられます。待ち時間も、判定するのがサーバだけでは無視されるので、検証者が履歴の順序と時刻をもとに判定します。

### 5.6 なくしたとき: 回復の経路がいちばん狙われる

パスキーをすべて失った利用者のために、多くのサービスは回復の経路を用意します。この経路は、攻撃者にとっては「自分の公開鍵を登録してもらう」経路でもあります。サポートに連絡するだけで登録し直せるなら、ここまでの対策は迂回されてしまいます。

まず、パスキーを 2 本以上登録してもらい、すべてを失いにくくします。同期されるパスキーも失いにくくする助けになりますが、6.2 節で述べる別の弱点を持ち込みます。それでも失った場合は、3.2 節と同じ本人確認で新しい公開鍵を紐づけ直し、古い公開鍵を失効させます。失効より前に履歴へ積まれた承認は、失効した後も検証できます。

### 5.7 ここまでの整理

| 案 | 防げるようになった攻撃 | 残る攻撃 |
| --- | --- | --- |
| 1. 監査ログ（イミュータブルな保管を含む） | 攻撃 1.1: 保管先へ送った記録を、後から書き換える、消す | 攻撃 1.2: 最初から偽の記録を書く<br>検証者に一部の記録だけを見せる（攻撃 4.1） |
| 2. パスキーの秘密鍵による操作の署名 | 攻撃 1.2: サーバだけで偽の記録を書く | 攻撃 2.1: 攻撃者の公開鍵を登録する<br>攻撃 2.2: 別の画面を見せて署名させる |
| 3. 本人確認との紐づけ | 攻撃 2.1: 攻撃者の公開鍵を登録する | 攻撃 2.2<br>攻撃 3.1: 攻撃者の `h` に署名させる（3.2 節の方式の場合） |
| 4. 独立した承認画面での表示 | 攻撃 2.2<br>攻撃 3.1 のうち、登録の途中ですり替える手口 | 攻撃 3.1 のうち、別の名目で署名させる手口<br>攻撃 4.1: 記録を隠す、見せ分ける<br>攻撃 4.2: 最初から記録しない<br>攻撃 4.3: 時刻を偽る |
| 運用（履歴、受領証、時刻、通知） | 攻撃 4.1、攻撃 4.2、攻撃 4.3（どれも、外に置いた後の分）<br>攻撃 3.1 の残りに、本人が気づけるようにする | 本人の秘密鍵や端末を攻撃者に使われる場合<br>本人確認そのものを突破される場合（6.1 節） |

どの対策も、検証者の手元の環境、発行者、承認画面の提供者、履歴を管理する組織や証人、監視と通知の経路が、サーバと同時に侵害されないことを前提にしています。また、利用者や検証者が実際に確かめなければ、攻撃があっても気づけません。

ここまでは、0 章で置いた「パスキーの秘密鍵を使えるのは本人だけで、端末は安全」という前提で考えてきました。次章では、この前提を崩します。

## 6. それでも残る課題: 本人の秘密鍵を、攻撃者に使われる

### 6.1 秘密鍵に求められる 3 つの性質

承認の署名が「本人が承認した」ことを意味するには、パスキーの秘密鍵が次の 3 つの性質を満たす必要があります。

1. **複製されない**: 秘密鍵が、本人の端末の外に出ない
2. **本人だけが使える**: 秘密鍵を使うときに、本人であることを確かめる（生体認証や PIN）
3. **表示が正しい**: 利用者が見て承認した内容と、署名の対象が一致する

前章までの対策は、公開鍵が誰のものか、サーバが見せる内容が正しいか、記録が消されていないかを守るものでした。どれも、本人の秘密鍵と端末が無事であることを前提にしています。この 3 つの性質が破れると、正規の公開鍵に対する正しい署名が、攻撃者の手で作られます。前章までの対策では、これを区別できません。

同じことは、身分証の秘密鍵と本人確認にも当てはまります。たとえば、カードと暗証番号を盗まれる場合、ウォレットの秘密鍵を預かる装置[^wallet-key]の運用者が侵害される場合、書類の写真と自撮りによる本人確認を偽造で通される場合です。このとき攻撃者は、サーバを侵害しなくても、正規の手順（5.6 節の再登録など）で自分のパスキーを登録できます。3.1 節の方式なら、操作に直接署名できます。検証者には、正しい本人確認の証拠に見えます。できるのは、5.5 節の通知と待ち時間で、本人が気づけるようにするところまでです。

### 6.2 同期パスキー: 同期の仕組みが侵害されると、正規の秘密鍵が攻撃者の端末に届く

ここで、2.1 節で置いた「秘密鍵は端末の外に出ない」という前提を外します。同期されるパスキーは、性質 1 を意図的に手放しています。秘密鍵は、パスキーの提供者（OS やパスワードマネージャー）のアカウントを通じて、利用者の複数の端末に同期されます。

[FIDO Alliance](https://fidoalliance.org/) の[白書](https://fidoalliance.org/white-paper-synced-passkey-deployment-emerging-practices-for-consumer-use-cases/)は、同期されるパスキーについて、4.3 節で次のように述べています[^fido-synced]。

> Using synced passkeys, however, may increase the attack surface in certain scenarios since passkeys are shared across multiple devices. For example, passkey providers may have different assurance levels; if a user is required to sign in to authenticate, an attacker could successfully compromise a user’s passkey provider to steal the user’s passkeys and add them to the attacker’s device as well. This means the attacker could hijack those passkeys.
>
> （訳）しかし、同期パスキーは複数の端末で共有されるため、その利用は、特定の状況では攻撃対象領域を広げる可能性がある。たとえば、パスキーの提供者によって保証レベルが異なる場合がある。利用者が認証のためにサインインを求められる場合、攻撃者は、利用者のパスキーの提供者を侵害して利用者のパスキーを盗み、それを攻撃者の端末にも追加できてしまう可能性がある。これは、攻撃者がそれらのパスキーを乗っ取れることを意味する。

同じ節では、対策の選択肢として、[RP（Relying Party）](https://www.w3.org/TR/webauthn-3/#relying-party)が管理する別の認証の方法と組み合わせることも挙げています。

> On the other hand, there are RPs that may choose to combine passkey authentication with existing SMS OTP/TOTP or other authentication methods managed by the RP. With this additional authentication, even if attackers compromise passkey provider accounts, attackers will not be able to access RP accounts.
>
> （訳）一方で、パスキーによる認証を、既存の SMS OTP/TOTP や、RP が管理するその他の認証方法と組み合わせることを選ぶ RP もある。この追加の認証があれば、攻撃者がパスキーの提供者のアカウントを侵害したとしても、RP のアカウントにはアクセスできない。

本記事の問題に当てはめると、次のようになります。攻撃者が Alice のパスキーの提供者のアカウントを侵害すると、Alice のパスキーの秘密鍵が攻撃者の端末に届くおそれがあります。攻撃者がその秘密鍵で作った署名は、Alice の正規の公開鍵で検証できます。パスキーの登録には何の変化もないので、5.5 節の監視や通知も働きません。

RP は、同期されるパスキーかどうかを、ある程度は知ることができます。WebAuthn の認証器のデータには、バックアップの対象になりうるか（[Backup Eligibility](https://www.w3.org/TR/webauthn-3/#backup-eligibility)）と、バックアップ済みか（[Backup State](https://www.w3.org/TR/webauthn-3/#backup-state)）を示すフラグがあります[^webauthn-bs]。

> Backup eligibility is signaled in authenticator data’s flags along with the current backup state.
>
> （訳）バックアップの適格性は、現在のバックアップの状態とともに、認証器データのフラグで示される。

しかし、これらのフラグは「どの端末で署名されたか」を教えてくれません。端末ごとの公開鍵を返す拡張（`devicePubKey`、のちの `supplementalPubKeys`）も提案されましたが、2024 年 8 月に仕様の草案から削除され、WebAuthn Level 3 には入っていません[^supplemental]。削除の理由は、変更の提案（PR #2109）に次のように書かれています。

> This extension will not have two interoperable implementations within the Level 3 timeframe.
>
> （訳）この拡張は、Level 3 の期間内に、相互運用可能な 2 つの実装を持つことはない。

### 6.3 端末に固有の秘密鍵を足す: 検知はできるが、区別はできない

同期パスキーの弱点を補う方法の 1 つは、端末の外に出ない秘密鍵をもう 1 つ用意し、その署名も付けることです。決済の分野に実例があります。4.2 節で紹介した SPC の Editor's Draft は、決済業界では端末を持っていることが第 2 の要素として重要であり、同期パスキーだけでは一部の規制環境で端末の所持の要件を満たさないという懸念が示されている、と書いています[^spc-bbk]。

> In the payments industry a signal of device possession plays an important role as a second factor. […] Although syncing improves the user experience for login use cases, concerns have been raised that synced passkeys alone do not satisfy device possession requirements in some regulatory environments.
>
> （訳）決済業界では、端末の所持を示すシグナルが、第 2 の要素として重要な役割を果たす。［…］同期はログインの用途では利用者の体験を向上させるが、一部の規制環境では、同期パスキーだけでは端末の所持の要件を満たさないという懸念が示されている。

そこで SPC は、[Browser Bound Key（BBK）](https://w3c.github.io/secure-payment-confirmation/#browser-bound-key)を導入しています。BBK は、ブラウザが作る追加の鍵ペアで、秘密鍵はその端末の中にだけあります。SPC では、パスキーの秘密鍵による署名に加えて、BBK の秘密鍵による署名が付きます。SPC 自身も、BBK による署名は追加のものであり、パスキーの秘密鍵による署名の代わりではないと明記しています[^spc-attack]。

> The BBK provides an additional signature, not a replacement for the passkey signature.
>
> （訳）BBK は追加の署名を提供するものであり、パスキーによる署名を置き換えるものではない。

BBK があれば、RP は「この承認は、以前と同じ端末で署名された」ことを確かめられます。SPC は、攻撃者が BBK の公開鍵をすり替えても、パスキーの秘密鍵による署名の検証で見つかると説明しています[^spc-attack]。

> The Relying Party will detect an incorrect signature when verifying the CollectedClientData (that contains the BBK public key) using the passkey public key.
>
> （訳）Relying Party は、（BBK の公開鍵を含む）CollectedClientData をパスキーの公開鍵で検証するときに、不正な署名を検知する。

ただし、この説明は、攻撃者がパスキーの秘密鍵を使えないことを前提にしています。

ここから先は、SPC の仕様に書かれている内容ではなく、仕様の記載から導いた推論です。攻撃者が同期されたパスキーを自分の端末で使うと、攻撃者の端末で新しい BBK が作られます。BBK の公開鍵は、パスキーの秘密鍵による署名の対象に含まれて届くので、RP から見ると、「利用者が新しい端末を買った」場合と区別がつきません。BBK でできるのは、「新しい端末からの承認である」と検知し、追加の確認や待ち時間を求めるところまでです。

### 6.4 端末が遠隔操作されたら: 署名は正しく、本人の端末で作られる

性質 1 を守るデバイス固定の秘密鍵でも、性質 2 と性質 3 が破れる場合があります。利用者の端末が遠隔操作のマルウェアに侵害された場合です。

このとき、攻撃者は利用者の端末の画面に偽の内容を表示し、利用者に生体認証をさせて、別の内容に署名させられます。あるいは、利用者が別の操作をしたタイミングに合わせて、署名を要求します。署名は、本人の端末の中で、本人の生体認証で、正しく作られます。検証者から見ると、正規の承認とまったく同じです。

攻撃 2.2 に似ていますが、違いは、**案 4 の独立した承認画面も信用できなくなる**ことです。端末が侵害されていれば、ブラウザやアプリの画面も偽れるからです。この場合に頼れるのは、カードリーダーの画面や別の端末のように、侵害された端末とは独立した表示だけです。

WebAuthn の Level 1 には、認証器そのものに取引の文面を表示させる [`txAuthSimple`](https://www.w3.org/TR/webauthn-1/#dom-authenticationextensionsclientinputs-txauthsimple) 拡張がありました。

> This extension allows for a simple form of transaction authorization. A Relying Party can specify a prompt string, intended for display on a trusted device on the authenticator.
>
> （訳）この拡張は、簡易な形式の取引の承認を可能にする。Relying Party は、認証器の信頼できる装置に表示することを意図したプロンプトの文字列を指定できる。

この拡張は、Level 2 にはありません。

これは暗号の限界でもあります。暗号で証明できるのは「この秘密鍵で、このデータに署名された」ことまでで、「本人がこの内容を理解し、意図して承認した」ことではありません。

### 6.5 この章の整理

この章の問題と対策をまとめると、次のようになります。

| 破れる性質 | 例 | 対策 | 対策の限界 |
| --- | --- | --- | --- |
| 1. 複製されない | 同期の仕組みの侵害 | デバイス固定の秘密鍵、BBK、RP が管理する別の要素 | 新しい端末と攻撃者の端末を区別できない。利便性が下がる |
| 2. 本人だけが使える | 端末の遠隔操作 | リスクに応じた追加の確認、待ち時間 | 正規の署名と区別できない |
| 3. 表示が正しい | 侵害された端末での偽の画面 | 端末から独立した表示（カードリーダーの画面、別の端末など） | 利便性が下がる。対応する環境が限られる |
| （本人確認が正しい） | カードと暗証番号の盗難、偽造した書類による本人確認 | 通知、待ち時間、複数の方式の組み合わせ | 正規の登録と区別できない |

どの対策も、「止める」のではなく「気づく」または「難しくする」にとどまります。

## 7. PSD2 はこの問題をどう扱っているか

### 7.1 dynamic linking は、署名の中身を定めている

EU の決済サービス指令（PSD2）の下の規制技術基準（[RTS 2018/389](https://eur-lex.europa.eu/eli/reg_del/2018/389/oj)）は、遠隔の電子決済で強力な顧客認証を行う場合に、dynamic linking を求めています[^rts5]。第 5 条第 1 項の要件は、次の 4 つです。

> (a) the payer is made aware of the amount of the payment transaction and of the payee;
> (b) the authentication code generated is specific to the amount of the payment transaction and the payee agreed to by the payer when initiating the transaction;
> (c) the authentication code accepted by the payment service provider corresponds to the original specific amount of the payment transaction and to the identity of the payee agreed to by the payer;
> (d) any change to the amount or the payee results in the invalidation of the authentication code generated.
>
> （訳）
> (a) 支払人が、決済取引の金額と受取人を知らされること。
> (b) 生成される認証コードが、支払人が取引を開始するときに同意した、決済取引の金額と受取人に固有であること。
> (c) 決済サービス事業者が受け入れる認証コードが、決済取引の元の特定の金額と、支払人が同意した受取人が誰であるかに対応すること。
> (d) 金額または受取人が変更されると、生成された認証コードが無効になること。

さらに第 5 条第 2 項は、金額と受取人に加えて、支払人に表示される情報についても、認証の全段階で機密性・真正性・完全性を守ることを求めています。

> payment service providers shall adopt security measures which ensure the confidentiality, authenticity and integrity of each of the following: (a) the amount of the transaction and the payee throughout all of the phases of the authentication; (b) the information displayed to the payer throughout all of the phases of the authentication including the generation, transmission and use of the authentication code.
>
> （訳）決済サービス事業者は、次のそれぞれの機密性、真正性、完全性を確保するセキュリティ対策を採用しなければならない。(a) 認証のすべての段階を通じた、取引の金額と受取人。(b) 認証コードの生成、送信、使用を含む、認証のすべての段階を通じて支払人に表示される情報。

第 1 項は案 2 の操作の署名に、第 2 項は案 4 と 6.1 節の性質 3（表示が正しい）に対応します。ただし、RTS は実現の技術を定めていません。[欧州銀行監督機構（EBA）](https://www.eba.europa.eu/)の [Q&A](https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2020_5366) は、認証コードが支払人の端末で計算される必要はないとしています[^qa5366]。

> The Delegated Regulation does not specify the technical solution as to how the dynamic linking requirements could be implemented. Therefore, it is not required that the authentication code is computed on and dynamically linked to the payer’s device.
>
> （訳）この委任規則は、dynamic linking の要件をどのように実装しうるかについて、技術的な解決策を定めていない。したがって、認証コードが支払人の端末で計算され、その端末に動的にリンクされることは求められない。

### 7.2 実際の方式は、第三者が検証できるかどうかで分かれる

技術が定められていないので、実際の方式はさまざまです。金額と受取人をどう見せ、認証コードをどう結びつけているかを並べると、次のようになります。

| 方式 | 内容の見せ方 | 認証コードへの結びつけ |
| --- | --- | --- |
| CAP（カードと専用端末）[^cap] | 利用者が口座番号と金額を端末に打ち込む | カードが、発行銀行との共有鍵で MAC を計算する |
| カード決済の 3-D Secure[^cavv] | カード発行者の認証画面 | 発行者側が認証コードを作り、決済のときに照合する |
| BankID（スウェーデン）[^bankid] | BankID のアプリ | 表示用に渡した文字列が、XML 署名に入る |
| EUDIW の TS12[^ts12] | ウォレットの確認画面 | `transaction_data` のハッシュを、ウォレットの秘密鍵で署名する |

記録を後から確かめる立場で見ると、これらは 2 つに分かれます。1 つは、CAP のように、検証する側も同じ鍵を持つ方式です。CAP を解析した論文は、鍵の関係を次のように説明しています。

> This session key is derived from a card master key shared between the issuing bank and the card, and the ATC.
>
> （訳）このセッション鍵は、発行銀行とカードが共有するカードのマスター鍵と、ATC（取引のカウンター）から導出される。

この方式では、銀行も正しい認証コードを作れます。そのため、銀行自身は記録を確かめられますが、銀行を信用しない第三者への証拠にはなりません。

もう 1 つは、公開鍵の署名を使う方式です。TS12 は、3.3 節の `transaction_data` を使い、Key Binding JWT（KB-JWT）に入る値 `jti` を PSD2 の認証コードとして扱います。

> Once verified, it serves as the Authentication Code required by [PSD2] for electronic payments.
>
> （訳）検証されると、それは、電子決済について [PSD2] が求める認証コードとしての役割を果たす。

受け取った側は、検証はできても、署名を作ることはできません。ウォレットの秘密鍵で取引の内容に署名するので、3.1 節の方式（4.2 節のウォレットの流れ）と同じ形です。

この違いは、事業者のデータベースやサーバが侵害されたときに表れます。それぞれの仕組みから整理すると、次のようになります。

| 攻撃者ができること | 共有鍵の方式 | 公開鍵の署名の方式 |
| --- | --- | --- |
| 取引の記録を書き換える | 銀行だけが気づける | 第三者も気づける |
| 検証用の鍵を使う | 偽の認証コードを作れる | 署名は作れない |
| 利用者と鍵の対応表を書き換える | 攻撃者の鍵を本人のものにできる | 対応表だけに頼ると同じ。発行者の証明があれば防げる（案 3） |
| 記録を消す | 防げない | 防げない（5.2 節） |

共有鍵を取り出せない専用の装置（HSM）に置けば、データベースの侵害だけでは鍵は漏れません。それでも、侵害されたサーバが装置に計算を頼める構成なら、偽造の余地は残ります。また、TS12 の証明を発行するのは決済サービス事業者です。その発行用の秘密鍵まで使われると、攻撃者のウォレットに本人名義の証明を発行されるおそれがあります。

dynamic linking が防ぐのは、利用者が承認してから事業者が受け付けるまでの間に、金額や受取人がすり替わることです。事業者のデータベースの書き換えを、第三者が後から見抜けることまでは求めていません。

### 7.3 所持の要素には、端末との結びつきを求めている

強力な顧客認証では、知識・所持・生体の 3 つの区分から、異なる 2 つ以上の要素を使います。PSD2 第 4 条第 30 号の定義は次の通りです。

> ‘strong customer authentication’ means an authentication based on the use of two or more elements categorised as knowledge (something only the user knows), possession (something only the user possesses) and inherence (something the user is) that are independent, in that the breach of one does not compromise the reliability of the others
>
> （訳）「強力な顧客認証」とは、知識（利用者だけが知っているもの）、所持（利用者だけが持っているもの）、生体（利用者自身であるもの）に分類される要素のうち 2 つ以上を用いた認証であって、1 つの要素が破られても他の要素の信頼性が損なわれないという意味で、それらの要素が互いに独立しているものをいう

EBA の 2019 年の [Opinion](https://www.eba.europa.eu/sites/default/files/documents/10180/2622242/4bf4e536-69a5-44a5-a685-de42e292ef78/EBA%20Opinion%20on%20SCA%20elements%20under%20PSD2%20.pdf) は、アプリ、ブラウザ、または鍵による所持の証拠には、それらと端末とを一意に結びつける過程が必要であり、端末と一意に結びつかないアプリやブラウザは所持の要素として認められないとしています[^eba-op]。

> approaches relying on mobile apps, web browsers or the exchange of (public and private) keys may also be evidence of possession, provided that they include a device-binding process that ensures a unique connection between the PSU’s app, browser or key and the device. […] By contrast, an app or web browser that does not ensure a unique connection with a device would not be a compliant possession element.
>
> （訳）モバイルアプリ、ウェブブラウザ、または（公開鍵と秘密鍵の）鍵の交換に依拠する方法も、PSU（決済サービスの利用者）のアプリ、ブラウザ、または鍵と、端末との一意の結びつきを確保する device-binding の過程を含むのであれば、所持の証拠となりうる。［…］これに対し、端末との一意の結びつきを確保しないアプリやウェブブラウザは、要件を満たす所持の要素とはならない。

これは、6.1 節の性質 1（複製されない）に対応します。SPC の BBK が、規制環境での端末の所持を意識して導入されたのは、この流れの中にあります。執筆時点で、同期パスキーが所持の要素にあたるかについて、規制当局が明示した見解は、調べた範囲では見つかりませんでした。

### 7.4 複製、端末の侵害、本人との関連付けにも要件がある

RTS には、本記事で挙げた問題に対応する要件が、ほかにもあります[^rts-other]。

第 7 条第 2 項は、所持の要素の複製を防ぐ措置を求めています。6.1 節の性質 1 にあたります。

> The use by the payer of those elements shall be subject to measures designed to prevent replication of the elements.
>
> （訳）支払人によるこれらの要素の使用は、要素の複製を防ぐよう設計された対策の対象としなければならない。

第 9 条第 2 項は、スマートフォンのような多目的の端末が侵害された場合に備える措置を求めています。6.4 節の問題にあたります。

> Payment service providers shall adopt security measures, where any of the elements of strong customer authentication or the authentication code itself is used through a multi-purpose device, to mitigate the risk which would result from that multi-purpose device being compromised.
>
> （訳）決済サービス事業者は、強力な顧客認証のいずれかの要素、または認証コードそのものが多目的の端末を通じて使用される場合、その多目的の端末が侵害されることから生じるリスクを軽減するためのセキュリティ対策を採用しなければならない。

第 24 条は、本人だけが認証の手段と安全に関連付けられるようにすることを求めています。案 3 にあたります。

> Payment service providers shall ensure that only the payment service user is associated, in a secure manner, with the personalised security credentials, the authentication devices and the software.
>
> （訳）決済サービス事業者は、個人用のセキュリティクレデンシャル、認証用の装置、ソフトウェアに、決済サービスの利用者だけが安全な方法で関連付けられることを確保しなければならない。

ただし、第 24 条の関連付けは「決済サービス事業者の責任の下にある安全な環境」で行うものとされています。事業者のサーバが侵害されても第三者が検証できることまでは、求めていません。

### 7.5 残りは、責任の配分で引き受けている

これらの要件は、リスクを下げるものですが、ゼロにはしません。PSD2 は、残りを決済サービス事業者の責任とすることで引き受けています。

まず第 72 条第 1 項は、利用者が承認を否認した場合に、取引が認証され、正確に記録されていたことなどを証明する責任を、決済サービス事業者に負わせています。

> it is for the payment service provider to prove that the payment transaction was authenticated, accurately recorded, entered in the accounts and not affected by a technical breakdown or some other deficiency of the service provided by the payment service provider.
>
> （訳）決済取引が認証され、正確に記録され、勘定に記帳されたこと、および、決済サービス事業者が提供するサービスの技術的な故障やその他の不備の影響を受けなかったことを証明するのは、決済サービス事業者である。

さらに第 72 条第 2 項は、決済サービス事業者が記録した支払手段の使用は、それだけでは承認や利用者の故意・重過失を証明するのに必ずしも十分でないと定めています[^psd2]。

> the use of a payment instrument recorded by the payment service provider, including the payment initiation service provider as appropriate, shall in itself not necessarily be sufficient to prove either that the payment transaction was authorised by the payer or that the payer acted fraudulently or failed with intent or gross negligence to fulfil one or more of the obligations under Article 69.
>
> （訳）決済サービス事業者（該当する場合は決済指図伝達サービス事業者を含む）が記録した支払手段の使用は、それ自体では、決済取引が支払人によって承認されたこと、または、支払人が詐欺的に行動したこと、もしくは第 69 条に基づく 1 つ以上の義務を故意または重過失によって履行しなかったことの、いずれを証明するのにも必ずしも十分ではない。

第 73 条は、承認されていない取引について、詐欺を疑う合理的な理由がある場合などを除き、決済サービス事業者に速やかな返金を求めています。

> the payer’s payment service provider refunds the payer the amount of the unauthorised payment transaction immediately, and in any event no later than by the end of the following business day, after noting or being notified of the transaction, except where the payer’s payment service provider has reasonable grounds for suspecting fraud and communicates those grounds to the relevant national authority in writing.
>
> （訳）支払人の決済サービス事業者は、取引に気づいた後、または通知を受けた後、直ちに、いかなる場合も翌営業日の終わりまでに、承認されていない決済取引の金額を支払人に返金する。ただし、支払人の決済サービス事業者が、詐欺を疑う合理的な理由を有し、その理由を関係する国内当局に書面で伝える場合を除く。

支払手段の紛失・盗難・不正流用による損失についても、利用者の負担は、詐欺や、故意・重過失による義務違反がない限り、限られた額（第 74 条第 1 項で最大 50 ユーロ）にとどまります。

> the payer may be obliged to bear the losses relating to any unauthorised payment transactions, up to a maximum of EUR 50, resulting from the use of a lost or stolen payment instrument or from the misappropriation of a payment instrument.
>
> （訳）支払人は、紛失した、もしくは盗まれた支払手段の使用、または支払手段の不正流用によって生じた、承認されていない決済取引に関する損失を、最大 50 ユーロまで負担する義務を負うことがある。

つまり、PSD2 の世界では、「誰が何を承認したか」の記録は、決済サービス事業者が自分の責任を果たしたと示すための証拠です。それで示しきれないときの損失は、原則として決済サービス事業者が負います。そのうえで、運用とセキュリティのリスクを管理する義務を、第 95 条で課しています。

> Member States shall ensure that payment service providers establish a framework with appropriate mitigation measures and control mechanisms to manage the operational and security risks, relating to the payment services they provide.
>
> （訳）加盟国は、決済サービス事業者が、提供する決済サービスに関する運用上およびセキュリティ上のリスクを管理するために、適切な軽減措置と管理の仕組みを備えた枠組みを確立することを確保しなければならない。

### 7.6 損失を引き受ける人がいない場面では

PSD2 の構図から分かるのは、技術でリスクを下げても残りは出るので、それを誰かが引き受ける必要があるということです。決済では、決済サービス事業者がそれを引き受けます。

一方で、損失を引き受ける人がいない場面もあります。社内の承認フロー、企業間の契約、監査のための記録などです。こうした場面では、「サーバの運用者を信じてください」とは言えません。運用者自身が、検証される側だからです。案 3 や案 4 のように、「誰が」と「何を」の根拠をサーバの外に置く仕組みは、こうした場面でこそ意味を持つと考えられます。

ただし、運用者そのものを信用しない場合は、条件が厳しくなります。運用者が自分で配るアプリや、自分で管理する履歴と通知は、独立した根拠になりません。残るのは、ブラウザやウォレット、国などの発行者、外部の証人のように、運用者の手が届かないものだけです。

## おわりに

冒頭の問いは、「サーバが完全に侵害されても、誰が何を承認したかを偽れない記録は作れるか」でした。

監査ログだけでは、侵害されたサーバが書いた偽の記録を見抜けません。パスキーの秘密鍵による操作の署名を残せば、サーバだけでは偽の記録を作れなくなります。しかし、攻撃者の公開鍵を登録されれば「誰が」が崩れ、別の画面を見せられれば「何を」が崩れます。「誰が」の根拠は本人確認の発行者へ、「何を」の根拠は独立した承認画面へ、記録の有無と時刻の根拠は外部の履歴へと移すことで、偽ることは段階的に難しくなります。

振り返ると、どの段階でも、していることは同じです。**サーバの主張でしかなかったものの根拠を、サーバの外に 1 つずつ移しています。** 信頼が要らなくなるわけではありません。サーバ 1 か所の侵害ですべてが偽れる状態から、サーバを侵害しただけでは偽れず、ほかの独立した相手も侵害するか、本人をだまさなければならない状態に変えているのです。

それでも、本人の秘密鍵や端末を攻撃者に使われる場合は残ります。暗号で証明できるのは「その秘密鍵で署名された」ことまでで、「本人が意図した」ことではないからです。冒頭の問いに答えるなら、「完全には作れない。ただし、偽るために侵害しなければならない相手を増やすことはできる」となります。偽れない記録を設計することは、結局、**何を信頼の起点にし、残りを誰が引き受けるか**を選ぶことだと言えます。本記事が、重要な操作の記録を設計するときの一助となれば幸いです。

コメントやご指摘などあれば、X（[@task4233](https://x.com/task4233)）までお寄せください。ここまでお読みいただき、ありがとうございました。

## 参考資料

- [Web Authentication: An API for accessing Public Key Credentials Level 3（W3C Recommendation、2026 年 8 月 25 日）](https://www.w3.org/TR/webauthn-3/)
- [Secure Payment Confirmation（W3C Editor's Draft、2026 年 11 月 30 日）](https://w3c.github.io/secure-payment-confirmation/)
- [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html)
- [Secure Payment Confirmation（Chrome for Developers）](https://developer.chrome.com/docs/payments/secure-payment-confirmation)
- [Digital Credentials（W3C Working Draft、2026 年 12 月 4 日）](https://www.w3.org/TR/digital-credentials/)
- [RFC 9162 Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162.html)
- [IETF Key Transparency（keytrans）Working Group](https://datatracker.ietf.org/wg/keytrans/about/)
- [FIDO Alliance, Synced Passkey Deployment: Emerging Practices for Consumer Use Cases（2024 年 5 月）](https://fidoalliance.org/white-paper-synced-passkey-deployment-emerging-practices-for-consumer-use-cases/)
- [Directive (EU) 2015/2366（PSD2）](https://eur-lex.europa.eu/eli/dir/2015/2366/oj)
- [Commission Delegated Regulation (EU) 2018/389（RTS on SCA and CSC）](https://eur-lex.europa.eu/eli/reg_del/2018/389/oj)
- [EBA Opinion on the elements of strong customer authentication under PSD2（EBA-Op-2019-06）](https://www.eba.europa.eu/sites/default/files/documents/10180/2622242/4bf4e536-69a5-44a5-a685-de42e292ef78/EBA%20Opinion%20on%20SCA%20elements%20under%20PSD2%20.pdf)
- [EBA Single Rulebook Q&A 2020_5366](https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2020_5366)
- [Drimer, Murdoch, Anderson, Optimised to Fail: Card Readers for Online Banking（2009 年）](https://www.cl.cam.ac.uk/~sjm217/papers/fc09optimised.pdf)
- [EUDI Wallet TS12: Electronic Payments SCA Implementation with Wallet（v1.0、2025 年 12 月 5 日）](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts12-electronic-payments-SCA-implementation-with-wallet.md)

[^object-lock]: [Amazon S3 の Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) や [Cloud Storage の Object Retention Lock](https://docs.cloud.google.com/storage/docs/object-lock) などの機能があります。
[^webauthn]: [Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/) の、アサーションの署名の生成（authenticatorGetAssertion の手順）と、`CollectedClientData` の `challenge` の定義を参照してください。
[^webauthn-verify]: [Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/) の 7.2 節「Verifying an Authentication Assertion」と、13.4.9 節「Validating the origin of a credential」を参照してください。
[^challenge]: [Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/#sctn-cryptographic-challenges) の 13.4.3 節は、リプレイ攻撃を防ぐため、`challenge` について “MUST be randomly generated by Relying Parties in an environment they trust”（訳: Relying Party が、信頼する環境で、ランダムに生成しなければならない）と定めています。`H(op)` は乱数そのものではないので、文言どおりに満たすとは言い切れません。本記事では、`op` に操作ごとの乱数 `r` を含めることで、推測できず、使い回しも検出できるという要件の目的を満たす、と考えています。そのためには、`r` をサーバが 16 バイト以上の乱数として毎回新しく作り、一度使った `challenge` を受け付けないようにする必要があります。侵害されたサーバにはこれを期待できないので、検証者も、同じ `op` が 2 回使われていないことを確かめます。なお、[Secure Payment Confirmation](https://www.w3.org/TR/secure-payment-confirmation/) の 1.1.1 節は、取引の情報を `challenge` に入れることを “a misuse of the challenge field (which is intended to defeat replay attacks)” としています。決済では、4.2 節の SPC を使えば `challenge` を乱数のままにできます。
[^webauthn-attestation]: [Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/) の 13.4.4 節「Attestation Limitations」を参照してください。attestation が示すのは認証器の種類や出どころで、その認証器を持っているのが誰かではありません。
[^webauthn-inject]: [Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/) の 13.4.8 節「Code injection attacks」を参照してください。
[^rts-other]: [Commission Delegated Regulation (EU) 2018/389](https://eur-lex.europa.eu/eli/reg_del/2018/389/oj) の第 7 条、第 9 条、第 24 条を参照してください。
[^supplemental]: [w3c/webauthn の PR #1957](https://github.com/w3c/webauthn/pull/1957)（`devicePubKey` から `supplementalPubKeys` への変更）と [PR #2109](https://github.com/w3c/webauthn/pull/2109)（削除）を参照してください。
[^webauthn-bs]: [Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/) の 4 章「Terminology」にある Backup Eligibility の定義と、6.1.3 節「Credential Backup State」を参照してください。
[^oid4vp-td]: [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) の 5.1 節（`transaction_data` パラメータの定義）、8.4 節「Transaction Data」、付録 B.3.3.1「A Profile of Transaction Data in SD-JWT VC」を参照してください。ウォレットは、知らない型の transaction data を含むリクエストを拒否しなければなりません。
[^oid4vp-aud]: [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) の 14.1.2 節は、提示に付ける所持の証明を、要求した Verifier の Client Identifier に結びつけることを求めています。SD-JWT VC では、Key Binding JWT の `aud` がこれにあたります（付録 B.3.6）。Digital Credentials API を経由する場合は、`origin:` を付けたオリジンが入ります。この場合、要求したのがサーバの Web ページなら、`aud` はサーバのオリジンになるので、見分ける手がかりにはなりません。
[^wallet-key]: ウォレットの秘密鍵は、アプリの中ではなく、端末の安全な領域や外部の装置に保管されます。EU の [Architecture and Reference Framework](https://eudi.dev/latest/main/04-high-level-architecture/) の 4.3.2 節は、保管する装置の例として、端末に組み込まれた Secure Element、スマートカード、ネットワーク越しに使う HSM を挙げています。
[^verify-cert]: ただし、署名の検証とは別に、身分証の証明書が失効していないかを確かめる手段は、方式によって限られます。たとえば JPKI では、署名用の電子証明書の失効の情報を求められるのは、行政機関や裁判所、国の認定を受けた事業者など、[法律](https://laws.e-gov.go.jp/law/414AC0000000153)の第 17 条が定める者に限られます。監査人が後から検証するなら、認定を受けた事業者に登録の時点で有効性を確かめてもらい、その結果を事業者の署名つきで残しておく、といった工夫が要ります。また、証拠には氏名や住所などの個人情報が含まれうるので、渡す範囲にも注意が必要です。
[^dc-api]: [Digital Credentials](https://www.w3.org/TR/digital-credentials/) は、執筆時点で W3C の Working Draft です。ブラウザと OS の対応状況は [Ecosystem Support](https://digitalcredentials.dev/ecosystem-support) を参照してください。Safari が受け付けるのは ISO 18013-7 Annex C の要求だけで、OpenID4VP の `transaction_data` は使えません。
[^ct]: [RFC 9162](https://www.rfc-editor.org/rfc/rfc9162.html) の 8.2 節「Monitor」、8.3 節「Auditing」、11.3 節「Misbehaving Logs」を参照してください。RFC 9162 は CT の 2.0 版で、Experimental の RFC です。執筆時点で Chrome と Apple が認めているログは、1.0 版（[RFC 6962](https://www.rfc-editor.org/rfc/rfc6962.html)）か、その Merkle tree と署名の形式を引き継ぐ [static-ct-api](https://c2sp.org/static-ct-api) にもとづいています。本文で引用した Monitor と Auditing の考え方は、どちらにも共通します。
[^rfc3161]: [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161.html) の 2.1 節は、タイムスタンプ局に、データのハッシュだけに時刻を付けること（“to only time-stamp a hash representation of the datum”）と、時刻を付ける対象を調べないこと（“not to examine the imprint being time-stamped in any way”）を求めています。
[^keytrans]: [IETF keytrans WG](https://datatracker.ietf.org/wg/keytrans/about/) の charter を参照してください。執筆時点で、architecture の文書は RFC Editor の待ち行列にあり、protocol の文書はインターネットドラフトです。ステータスは参照時に最新を確認してください。
[^keytrans-arch]: [Key Transparency Architecture（draft-ietf-keytrans-architecture-13）](https://datatracker.ietf.org/doc/html/draft-ietf-keytrans-architecture-13) の第 7 章「Security Considerations」を参照してください。KT は Key Transparency、ラベルは利用者の ID などの検索の見出しを指します。
[^fido-synced]: [Synced Passkey Deployment: Emerging Practices for Consumer Use Cases](https://fidoalliance.org/white-paper-synced-passkey-deployment-emerging-practices-for-consumer-use-cases/) の 4.3 節「Why additional authentication methods may be needed for some use cases?」を参照してください。
[^spc-bbk]: [Secure Payment Confirmation](https://w3c.github.io/secure-payment-confirmation/) の 1.1.3 節「Cryptographic evidence of device binding」を参照してください。
[^spc-attack]: [Secure Payment Confirmation](https://w3c.github.io/secure-payment-confirmation/) の 11.3 節「Attacker generated Browser Bound Key」を参照してください。
[^wallet-example]: 画面は、EUDIW（European Digital Identity Wallet、EU の制度にもとづくウォレット）の[リファレンス実装（Android 版）](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui)を筆者が改造し、送金の承認を表す独自の型を表示できるようにしたものです。値はテスト用です。

[^spc]: 執筆時点で、W3C の [Candidate Recommendation Draft](https://www.w3.org/TR/secure-payment-confirmation/) です。[Chrome の公式ドキュメント](https://developer.chrome.com/docs/payments/secure-payment-confirmation)によると、Android、macOS、Windows の Chromium 系ブラウザ（Chrome や Edge など）で使えます。Linux、ChromeOS、iOS、Android WebView では使えません。
[^rts5]: [Commission Delegated Regulation (EU) 2018/389](https://eur-lex.europa.eu/eli/reg_del/2018/389/oj) の第 5 条「Dynamic linking」を参照してください。
[^qa5366]: [EBA Q&A 2020_5366](https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2020_5366) を参照してください。同じ回答は、第 5 条第 2 項の表示の完全性の要件が引き続き適用されることも確認しています。
[^eba-op]: [EBA-Op-2019-06](https://www.eba.europa.eu/sites/default/files/documents/10180/2622242/4bf4e536-69a5-44a5-a685-de42e292ef78/EBA%20Opinion%20on%20SCA%20elements%20under%20PSD2%20.pdf) の第 26 段落を参照してください。
[^psd2]: [Directive (EU) 2015/2366](https://eur-lex.europa.eu/eli/dir/2015/2366/oj) の第 72 条、第 73 条、第 74 条、第 95 条を参照してください。
[^cap]: [Optimised to Fail: Card Readers for Online Banking](https://www.cl.cam.ac.uk/~sjm217/papers/fc09optimised.pdf) を参照してください。口座番号と金額を使うのは Sign モードです。2009 年の論文なので、現在の運用とは異なる可能性があります。
[^cavv]: Visa の [CAVV Version 7](https://usa.visa.com/dam/VCOM/global/support-legal/documents/cavv-vbn-public.pdf) の説明では、発行者側の ACS が CAVV を作り、Version 7 では加盟店名と金額などの項目が加わりました。Visa の[実装ガイド](https://www.visa.es/content/dam/VCOM/regional/ve/unitedkingdom/PDF/sca/Visa-PSD2-SCA-for-Remote-Electronic-Transactions-Implementation-Guide.pdf)（Version 5.2、2026 年 7 月）の 3.2.7.1 節は、CAVV を、金額と受取人の “cryptographic representation” であり、元のデータそのものを含むとは限らないと説明しています。
[^bankid]: [BankID の開発者向け文書](https://developers.bankid.com/llms-full.txt)の `userVisibleData` の説明を参照してください。
[^ts12]: [EUDI Wallet TS12](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts12-electronic-payments-SCA-implementation-with-wallet.md) の 3.6 節と 4.3.1 節を参照してください。
