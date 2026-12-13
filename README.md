# seats-mainhall

五樓會堂排椅子預排工具。輸入總張數、分區數、走道寬、排距、距舞台距離，自動排出朝向舞台的弧形座位，並檢查排不排得下。

網址：https://seats.truth.org.tw

## 檔案

- `index.html`：整個工具（不需要伺服器）
- `bg.webp`：會堂平面圖（原圖 1/150，1px = 3.15 cm）
- `presets.json`：固定方案，網頁上的「固定方案」選單從這裡讀
- `CNAME`：GitHub Pages 自訂網域

## 設定格式

分享連結 `#s=` 後面是下面這個 JSON 的 base64url，`presets.json` 的 `cfg` 也是同一格式：

```json
{"v":1,"target":300,"n":5,"aisle":100,"stageGap":206,"W":50,"D":51.5,"gap":0,"pitch":90,
 "wall":75,"obsGap":50,"doorDepth":120,"maxRow":0,
 "obs":[{"name":"高台 A","x":740,"y":740,"w":200,"h":100,"a":-40}],
 "cuts":[3.5,3.8,4.1,4.4]}
```

長度單位都是公分；`cuts` 是走道角度（弧度，從舞台圓心量），省略時自動平均分區。
