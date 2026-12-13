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
 "counts":[null,7,7,7,null]}
```

長度單位都是公分；`counts` 是各區每排張數，靠牆兩區固定排到牆邊（填 null），中間各區填 null 時照第一排長度自動平均。

## 排列規則

1. 中間各區每排張數固定，從第一排排到最後一排
2. 走道寬度固定，是平行的直線
3. 靠牆兩區從走道邊對齊排到牆邊，張數不固定
