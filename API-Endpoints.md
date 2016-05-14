# Seishun API Endpoints

## for Guchi App

### `/guchi/sign_up`

- GuchiUserを追加
- Icon, Sex を選択、Nameを入力
- セッションに入れる(sign in後と同じ状態

#### request
```json
{"name": "hoge", "icon_id" 1, "sex_id" 1}
```
#### response
`guchi_user object`

### `/guchi/sign_in`

- 名前だけで認証
- セッション入れる

#### request
```json
{"name": "hoge"}
```
#### response
`guchi_user object`



### `/guchi/guchis`
#### response
`my guchi objects`

- reply を含まない

### `/guchi/guchis/:guchi_id/`
#### response
`guchi object include replie objects`
- reply を含む

### `/guchi/reply`
#### request
```json
{
  "guchi_id": (Number),
  "content": (String)
}
```

- reply を作る



## for Deai App

### `/deai/sign_in`
#### request
```json
{"name": "hoge"}
```

- guchi の時同様

#### response
`deai_user object`

### `/deai/guchis`
#### response
`randomized 5 ~ 10 guchi objects`

- 重み付けする?
- まだリプライをしていない愚痴一覧

### `/deai/guchis/replied`
#### response
`guchi objects`

- リプライを含むかは随時
- リプライ済みの愚痴一覧

### `/deai/guchis/:guchi_id/`
#### response
`guchi object include replie objects`

### `/deai/reply`
#### request
```json
{
  "guchi_id": (Number),
  "content": (String)
}
```

### リプライは愚痴側と同じインターフェース(エンドポイントは違う)



### マスターデータを返すAPIが必要

`/master_data`