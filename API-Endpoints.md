# Seishun API Endpoints

## for Guchi App

### `/guchi/login`
#### request
```json
{"name": "hoge"}
```
#### response
`guchi_user object`

### `/guchi/guchis`
#### response
`my guchi objects`

### `/guchi/guchis/:guchi_id/`
#### response
`guchi object include replie objects`

### `/guchi/reply`
#### request
```json
{
  "guchi_id": (Number),
  "content": (String)
}
```

## for Deai App

### `/deai/login`
#### request
```json
{"name": "hoge"}
```
#### response
`deai_user object`

### `/deai/guchis`
#### response
`randomized 5 ~ 10 guchi objects`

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