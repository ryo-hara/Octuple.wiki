# コーディング規約
## 命名規則
### Class
### 関数
### 変数
## その他
### var型の利用について
- 利用はなるべく避ける。
- ただし、長い名前の型は基本的にvar型の利用を推奨。

` XLWorkbook　workbook = new XLWorkbook("test.xlsx");` 

` var workbook = new XLWorkbook("test.xlsx");` 

後者の方が簡潔

- 特にXLWorkbook型の宣言は公式ClosedXMLの公式wikiでもvarを使ってるのでそれに準拠します。
