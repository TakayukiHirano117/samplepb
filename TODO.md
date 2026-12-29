# TODO

## Goコードの生成をBufのリモートプラグインに切り替える

今は`make proto`で`protoc`を実行し、自分のPCに入れたプラグインでGoコードを生成している。これを`buf generate`に変え、Buf社のサーバーにあるプラグインを使う。`.proto`の内容はBuf社のサーバーに送られる。

- [ ] `proto/`の4ファイルの`go_package`を変える（`/pb`のままだと`expected to be relative`というエラーになる）

  ```proto
  option go_package = "./pb";
  ```

- [ ] `samplepb`の直下に`buf.gen.yaml`を作る

  ```yaml
  version: v2
  plugins:
    - remote: buf.build/protocolbuffers/go:v1.36.12
      out: .
    - remote: buf.build/grpc/go:v1.6.2
      out: .
  ```

- [ ] `Makefile`の`proto`を書き換える（`buf generate`の前はタブ）

  ```makefile
  .PHONY: proto
  proto:
  	buf generate
  ```

- [ ] `make proto`を実行し、`pb/`の6ファイルが更新されることを確認する
- [ ] `go mod tidy`と`go build ./...`を実行し、エラーが出ないことを確認する
