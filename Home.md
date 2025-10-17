<!DOCTYPE html>
<html>
<head>
    
    <meta http-equiv="content-type" content="text/html; charset=UTF-8" />
    
<style>
  body {
    background-image: url("data:image/svg+xml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHdpZHRoPScxNjAnIGhlaWdodD0nMTYwJz4KICA8cmVjdCB3aWR0aD0nMTAwJScgaGVpZ2h0PScxMDAlJyBmaWxsPScjZmJmN2VmJy8+CiAgPGcgb3BhY2l0eT0nMC4xOCc+CiAgICA8Y2lyY2xlIGN4PScyMCcgY3k9JzMwJyByPScxLjInIGZpbGw9JyNhODlmOGUnLz4KICAgIDxjaXJjbGUgY3g9JzgwJyBjeT0nNjAnIHI9JzEuMCcgZmlsbD0nI2I5YjA5YycvPgogICAgPGNpcmNsZSBjeD0nMTQwJyBjeT0nMTEwJyByPScxLjQnIGZpbGw9JyNhODlmOGUnLz4KICAgIDxjaXJjbGUgY3g9JzEwMCcgY3k9JzE0MCcgcj0nMC45JyBmaWxsPScjYjliMDljJy8+CiAgICA8Y2lyY2xlIGN4PSc0MCcgY3k9JzEyMCcgcj0nMS4xJyBmaWxsPScjYTg5ZjhlJy8+CiAgICA8Y2lyY2xlIGN4PScxMjAnIGN5PSczMCcgcj0nMS4wJyBmaWxsPScjYjliMDljJy8+CiAgICA8Y2lyY2xlIGN4PSc2MCcgY3k9JzkwJyByPScxLjMnIGZpbGw9JyNhODlmOGUnLz4KICA8L2c+Cjwvc3ZnPg==");
    background-repeat: repeat;
    background-size: 320px 320px;
  }
  .leaflet-control-attribution {
    background: rgba(255,255,240,0.8);
    border-radius: 6px;
    padding: 2px 6px;
  }
</style>
    
        <script>
            L_NO_TOUCH = false;
            L_DISABLE_3D = false;
        </script>
    
    <style>html, body {width: 100%;height: 100%;margin: 0;padding: 0;}</style>
    <style>#map {position:absolute;top:0;bottom:0;right:0;left:0;}</style>
    <script src="https://cdn.jsdelivr.net/npm/leaflet@1.6.0/dist/leaflet.js"></script>
    <script src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.2.0/js/bootstrap.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Leaflet.awesome-markers/2.0.2/leaflet.awesome-markers.js"></script>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/leaflet@1.6.0/dist/leaflet.css"/>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css"/>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap-theme.min.css"/>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.6.3/css/font-awesome.min.css"/>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/Leaflet.awesome-markers/2.0.2/leaflet.awesome-markers.css"/>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/python-visualization/folium/folium/templates/leaflet.awesome.rotate.min.css"/>
    
            <meta name="viewport" content="width=device-width,
                initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
            <style>
                #map_f9e9fd73926df2d525601a17004a27dd {
                    position: relative;
                    width: 100.0%;
                    height: 100.0%;
                    left: 0.0%;
                    top: 0.0%;
                }
            </style>
        
    <script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet.markercluster/1.1.0/leaflet.markercluster.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet.markercluster/1.1.0/MarkerCluster.css"/>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet.markercluster/1.1.0/MarkerCluster.Default.css"/>
</head>
<body>
    
    
<div style="position: fixed; bottom: 20px; left: 20px; z-index: 9999; 
     background: rgba(255, 255, 240, 0.9); padding: 10px 12px; border-radius: 10px; 
     box-shadow: 0 2px 8px rgba(0,0,0,0.15);
     font-family:'Hiragino Sans','Noto Sans JP',sans-serif; font-size:12px; color:#3b3a2e;">
  <div style="font-weight:700; margin-bottom:6px;">凡例（旅風・和紙）</div>
  <div><span style="display:inline-block;width:10px;height:10px;background:#006400;border-radius:2px;margin-right:6px;"></span>企業系</div>
  <div><span style="display:inline-block;width:10px;height:10px;background:#008000;border-radius:2px;margin-right:6px;"></span>大学系</div>
  <div><span style="display:inline-block;width:10px;height:10px;background:#FFA500;border-radius:2px;margin-right:6px;"></span>公立・観光</div>
  <div><span style="display:inline-block;width:10px;height:10px;background:#5f9ea0;border-radius:2px;margin-right:6px;"></span>その他</div>
</div>
    
            <div class="folium-map" id="map_f9e9fd73926df2d525601a17004a27dd" ></div>
        
</body>
<script>
    
    
            var map_f9e9fd73926df2d525601a17004a27dd = L.map(
                "map_f9e9fd73926df2d525601a17004a27dd",
                {
                    center: [36.2048, 138.2529],
                    crs: L.CRS.EPSG3857,
                    zoom: 5.0,
                    zoomControl: true,
                    preferCanvas: false,
                }
            );
            L.control.scale().addTo(map_f9e9fd73926df2d525601a17004a27dd);

            

        
    
            var tile_layer_7c225b1b56994f1b940a25f37cd4e9a9 = L.tileLayer(
                "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
                {"attribution": "Data by \u0026copy; \u003ca href=\"http://openstreetmap.org\"\u003eOpenStreetMap\u003c/a\u003e, under \u003ca href=\"http://www.openstreetmap.org/copyright\"\u003eODbL\u003c/a\u003e.", "detectRetina": false, "maxNativeZoom": 18, "maxZoom": 18, "minZoom": 0, "noWrap": false, "opacity": 1, "subdomains": "abc", "tms": false}
            ).addTo(map_f9e9fd73926df2d525601a17004a27dd);
        
    
            var marker_cluster_e1b9e4cb94e5574582658daa40b9fc35 = L.markerClusterGroup(
                {}
            );
            map_f9e9fd73926df2d525601a17004a27dd.addLayer(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var marker_2d4faf781fc7cf79c27b7bb861d5a037 = L.marker(
                [35.6295, 139.4048],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_f9c78f7a6222af8e7221dd5cc686d7cd = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_2d4faf781fc7cf79c27b7bb861d5a037.setIcon(icon_f9c78f7a6222af8e7221dd5cc686d7cd);
        
    
        var popup_4d982a7f5149a4f72de37fc05ce3f555 = L.popup({"maxWidth": 360});

        
            var html_6e60b1fac31dcac8cd02fec5846e94e9 = $(`<div id="html_6e60b1fac31dcac8cd02fec5846e94e9" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">東京薬科大学 薬用植物園</div>       <div><b>所在地:</b> 東京都八王子市堀之内1432-1</div>       <div><b>最寄駅:</b> 京王堀之内駅 徒歩15分</div>       <div><b>公開:</b> 平日9:00–16:30 一般公開日あり / <b>週末:</b> 公開日以外は休 / <b>予約:</b> 要予約</div>       <div style="margin-top:4px;">         <a href="https://www.toyaku.ac.jp/" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=東京薬科大学 薬用植物園 東京都八王子市堀之内1432-1" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_4d982a7f5149a4f72de37fc05ce3f555.setContent(html_6e60b1fac31dcac8cd02fec5846e94e9);
        

        marker_2d4faf781fc7cf79c27b7bb861d5a037.bindPopup(popup_4d982a7f5149a4f72de37fc05ce3f555)
        ;

        
    
    
            marker_2d4faf781fc7cf79c27b7bb861d5a037.bindTooltip(
                `<div>
                     東京薬科大学 薬用植物園
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_3ed351bbc2b70769468797b800713500 = L.marker(
                [35.6199, 139.7149],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_ec2bfb2a0a3e305d0ac45d38fb6a724e = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_3ed351bbc2b70769468797b800713500.setIcon(icon_ec2bfb2a0a3e305d0ac45d38fb6a724e);
        
    
        var popup_ad38f788d39e2cda054487b11626e3a7 = L.popup({"maxWidth": 360});

        
            var html_f6e36e01e37fd615a7f228ba0d76e54a = $(`<div id="html_f6e36e01e37fd615a7f228ba0d76e54a" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">星薬科大学 薬用植物園</div>       <div><b>所在地:</b> 東京都品川区荏原2-4-41</div>       <div><b>最寄駅:</b> 東急池上線 戸越銀座駅 徒歩7分</div>       <div><b>公開:</b> 平日9:00–17:00 / <b>週末:</b> 土日祝休 / <b>予約:</b> 要予約</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=星薬科大学 薬用植物園 東京都品川区荏原2-4-41" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_ad38f788d39e2cda054487b11626e3a7.setContent(html_f6e36e01e37fd615a7f228ba0d76e54a);
        

        marker_3ed351bbc2b70769468797b800713500.bindPopup(popup_ad38f788d39e2cda054487b11626e3a7)
        ;

        
    
    
            marker_3ed351bbc2b70769468797b800713500.bindTooltip(
                `<div>
                     星薬科大学 薬用植物園
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_197b61dbd051ddd97f8ea87da17f948a = L.marker(
                [35.7329, 139.4559],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_828cbb7bfd95b46fecc331deba1d118f = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_197b61dbd051ddd97f8ea87da17f948a.setIcon(icon_828cbb7bfd95b46fecc331deba1d118f);
        
    
        var popup_3677806785f1b51855ea14b7ee95157d = L.popup({"maxWidth": 360});

        
            var html_4ae6d5a34f7b981844ee2c4ec3a58d72 = $(`<div id="html_4ae6d5a34f7b981844ee2c4ec3a58d72" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">東京都薬用植物園</div>       <div><b>所在地:</b> 東京都小平市中島町21-1</div>       <div><b>最寄駅:</b> 西武拝島線 東大和市駅 徒歩2分</div>       <div><b>公開:</b> 9:00–16:30（月休） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="https://www.tokyo-eiken.go.jp/lb_iyaku/plant/" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=東京都薬用植物園 東京都小平市中島町21-1" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_3677806785f1b51855ea14b7ee95157d.setContent(html_4ae6d5a34f7b981844ee2c4ec3a58d72);
        

        marker_197b61dbd051ddd97f8ea87da17f948a.bindPopup(popup_3677806785f1b51855ea14b7ee95157d)
        ;

        
    
    
            marker_197b61dbd051ddd97f8ea87da17f948a.bindTooltip(
                `<div>
                     東京都薬用植物園
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_f78b99718d9a47a0192a5f00287331e9 = L.marker(
                [35.7196, 139.7448],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_42e783ea0ce6291d99eb647867bbb12c = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_f78b99718d9a47a0192a5f00287331e9.setIcon(icon_42e783ea0ce6291d99eb647867bbb12c);
        
    
        var popup_cbe3648a773919ccf0f7f090b1291ad0 = L.popup({"maxWidth": 360});

        
            var html_78c087c81c00db0f4f1bdefbb4432392 = $(`<div id="html_78c087c81c00db0f4f1bdefbb4432392" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">小石川植物園（東京大学附属）</div>       <div><b>所在地:</b> 東京都文京区白山3-7-1</div>       <div><b>最寄駅:</b> 都営三田線 白山駅 徒歩10分</div>       <div><b>公開:</b> 9:00–16:30（月休） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="https://koishikawa-bg.jp/" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=小石川植物園（東京大学附属） 東京都文京区白山3-7-1" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_cbe3648a773919ccf0f7f090b1291ad0.setContent(html_78c087c81c00db0f4f1bdefbb4432392);
        

        marker_f78b99718d9a47a0192a5f00287331e9.bindPopup(popup_cbe3648a773919ccf0f7f090b1291ad0)
        ;

        
    
    
            marker_f78b99718d9a47a0192a5f00287331e9.bindTooltip(
                `<div>
                     小石川植物園（東京大学附属）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_1fb404f3a23b7a8947dc67785833b450 = L.marker(
                [35.6886, 140.0592],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_f1a1831cdfdcf8e971c7ad6529e248ba = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_1fb404f3a23b7a8947dc67785833b450.setIcon(icon_f1a1831cdfdcf8e971c7ad6529e248ba);
        
    
        var popup_f9534e7d914bdbdd9b0d443fcb0efaa9 = L.popup({"maxWidth": 360});

        
            var html_d57fb14bc5ef1629ed0a56f3a4bcd533 = $(`<div id="html_d57fb14bc5ef1629ed0a56f3a4bcd533" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">東邦大学 薬用植物園</div>       <div><b>所在地:</b> 千葉県船橋市三山2-2-1</div>       <div><b>最寄駅:</b> 新京成線 薬園台駅 徒歩15分</div>       <div><b>公開:</b> 平日9:00–16:00 公開日あり / <b>週末:</b> 土日祝 原則休 / <b>予約:</b> 要予約</div>       <div style="margin-top:4px;">         <a href="https://www.toho-u.ac.jp/phar/event/herbary.html" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=東邦大学 薬用植物園 千葉県船橋市三山2-2-1" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_f9534e7d914bdbdd9b0d443fcb0efaa9.setContent(html_d57fb14bc5ef1629ed0a56f3a4bcd533);
        

        marker_1fb404f3a23b7a8947dc67785833b450.bindPopup(popup_f9534e7d914bdbdd9b0d443fcb0efaa9)
        ;

        
    
    
            marker_1fb404f3a23b7a8947dc67785833b450.bindTooltip(
                `<div>
                     東邦大学 薬用植物園
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_bcf882b1f4d03e6a3d7a6289f1003933 = L.marker(
                [35.5548, 139.4638],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_a104f3f16c9bd32ab9d9e79233182d75 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_bcf882b1f4d03e6a3d7a6289f1003933.setIcon(icon_a104f3f16c9bd32ab9d9e79233182d75);
        
    
        var popup_8a353d65b0da450425fa1789a6ce5e16 = L.popup({"maxWidth": 360});

        
            var html_14466cc6358baa158875e4d7463addc6 = $(`<div id="html_14466cc6358baa158875e4d7463addc6" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">昭和薬科大学 薬用植物園</div>       <div><b>所在地:</b> 東京都町田市東玉川学園3-3165</div>       <div><b>最寄駅:</b> 小田急線 玉川学園前 徒歩10分</div>       <div><b>公開:</b> 平日9:00–17:00 / <b>週末:</b> 土日祝休 / <b>予約:</b> 要予約</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=昭和薬科大学 薬用植物園 東京都町田市東玉川学園3-3165" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_8a353d65b0da450425fa1789a6ce5e16.setContent(html_14466cc6358baa158875e4d7463addc6);
        

        marker_bcf882b1f4d03e6a3d7a6289f1003933.bindPopup(popup_8a353d65b0da450425fa1789a6ce5e16)
        ;

        
    
    
            marker_bcf882b1f4d03e6a3d7a6289f1003933.bindTooltip(
                `<div>
                     昭和薬科大学 薬用植物園
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_3b76c2af53ea1a1eceea84998d518775 = L.marker(
                [43.06417, 141.34694],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_5f25da6b7c56c796610d485f16568657 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "cadetblue", "prefix": "glyphicon"}
            );
            marker_3b76c2af53ea1a1eceea84998d518775.setIcon(icon_5f25da6b7c56c796610d485f16568657);
        
    
        var popup_e2a02bd6803f98f635270f48d67509e1 = L.popup({"maxWidth": 360});

        
            var html_5d6b85711f69d21a568cd2f1bd91e8c4 = $(`<div id="html_5d6b85711f69d21a568cd2f1bd91e8c4" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">北海道立十勝エコロジーパーク（薬草・ハーブ区画）</div>       <div><b>所在地:</b> 北海道音更町</div>       <div><b>最寄駅:</b> JR帯広駅→バス</div>       <div><b>公開:</b> 9:00–17:00（季節変動） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=北海道立十勝エコロジーパーク（薬草・ハーブ区画） 北海道音更町" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: その他</div>     </div>     </div>`)[0];
            popup_e2a02bd6803f98f635270f48d67509e1.setContent(html_5d6b85711f69d21a568cd2f1bd91e8c4);
        

        marker_3b76c2af53ea1a1eceea84998d518775.bindPopup(popup_e2a02bd6803f98f635270f48d67509e1)
        ;

        
    
    
            marker_3b76c2af53ea1a1eceea84998d518775.bindTooltip(
                `<div>
                     北海道立十勝エコロジーパーク（薬草・ハーブ区画）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_72ae35a508b2aa393cc4615d20c1c953 = L.marker(
                [43.06417, 141.34694],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_4554f0ded0889dd1f8cc1ed3b1cd010a = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "cadetblue", "prefix": "glyphicon"}
            );
            marker_72ae35a508b2aa393cc4615d20c1c953.setIcon(icon_4554f0ded0889dd1f8cc1ed3b1cd010a);
        
    
        var popup_8a06318193648e86f276533142f557bb = L.popup({"maxWidth": 360});

        
            var html_c059a59a50b01b1193eadc5d4da8d8b8 = $(`<div id="html_c059a59a50b01b1193eadc5d4da8d8b8" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">登別マリンパークニクス ガーデン（ハーブ）</div>       <div><b>所在地:</b> 北海道登別市</div>       <div><b>最寄駅:</b> JR登別駅→バス</div>       <div><b>公開:</b> 10:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=登別マリンパークニクス ガーデン（ハーブ） 北海道登別市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: その他</div>     </div>     </div>`)[0];
            popup_8a06318193648e86f276533142f557bb.setContent(html_c059a59a50b01b1193eadc5d4da8d8b8);
        

        marker_72ae35a508b2aa393cc4615d20c1c953.bindPopup(popup_8a06318193648e86f276533142f557bb)
        ;

        
    
    
            marker_72ae35a508b2aa393cc4615d20c1c953.bindTooltip(
                `<div>
                     登別マリンパークニクス ガーデン（ハーブ）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_d21e68d7d586b05dd1fda19673429dca = L.marker(
                [39.71861, 140.1025],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_c11266a597950bba72f9f2dc4a75f93c = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_d21e68d7d586b05dd1fda19673429dca.setIcon(icon_c11266a597950bba72f9f2dc4a75f93c);
        
    
        var popup_9ea8f1c3068567abdd3878d73568140a = L.popup({"maxWidth": 360});

        
            var html_3f40a04d9db848e5be93ec7182dd7e10 = $(`<div id="html_3f40a04d9db848e5be93ec7182dd7e10" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">秋田県立小泉潟公園 県立博物館薬草園</div>       <div><b>所在地:</b> 秋田県秋田市</div>       <div><b>最寄駅:</b> JR秋田駅→バス</div>       <div><b>公開:</b> 9:30–16:30（月休） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=秋田県立小泉潟公園 県立博物館薬草園 秋田県秋田市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_9ea8f1c3068567abdd3878d73568140a.setContent(html_3f40a04d9db848e5be93ec7182dd7e10);
        

        marker_d21e68d7d586b05dd1fda19673429dca.bindPopup(popup_9ea8f1c3068567abdd3878d73568140a)
        ;

        
    
    
            marker_d21e68d7d586b05dd1fda19673429dca.bindTooltip(
                `<div>
                     秋田県立小泉潟公園 県立博物館薬草園
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_a8eabd0444e189c72d9eb86c52cb3b99 = L.marker(
                [38.24056, 140.36333],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_4ef46c8eb655799f1a717181c6b28649 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_a8eabd0444e189c72d9eb86c52cb3b99.setIcon(icon_4ef46c8eb655799f1a717181c6b28649);
        
    
        var popup_e36859e1bceca48cbd8678755f7a04d2 = L.popup({"maxWidth": 360});

        
            var html_b094a300ca7997aed85985f7b437d10b = $(`<div id="html_b094a300ca7997aed85985f7b437d10b" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">山形大学農学部 附属フィールド（薬用区画）</div>       <div><b>所在地:</b> 山形県鶴岡市</div>       <div><b>最寄駅:</b> 鶴岡駅→バス</div>       <div><b>公開:</b> 平日9:00–17:00 / <b>週末:</b> 土日祝休 / <b>予約:</b> 要予約（学内）</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=山形大学農学部 附属フィールド（薬用区画） 山形県鶴岡市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_e36859e1bceca48cbd8678755f7a04d2.setContent(html_b094a300ca7997aed85985f7b437d10b);
        

        marker_a8eabd0444e189c72d9eb86c52cb3b99.bindPopup(popup_e36859e1bceca48cbd8678755f7a04d2)
        ;

        
    
    
            marker_a8eabd0444e189c72d9eb86c52cb3b99.bindTooltip(
                `<div>
                     山形大学農学部 附属フィールド（薬用区画）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_e0114f714ed64de64f5dd9f69e4ade9f = L.marker(
                [38.26889, 140.87194],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_0b6fa071b929dc2e6c748d858a46c7e7 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_e0114f714ed64de64f5dd9f69e4ade9f.setIcon(icon_0b6fa071b929dc2e6c748d858a46c7e7);
        
    
        var popup_2ae421a0981d3acd46b2bbd4788ddada = L.popup({"maxWidth": 360});

        
            var html_f118d087789c9397befd2a430e966e38 = $(`<div id="html_f118d087789c9397befd2a430e966e38" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">東北薬科大学（現：東北医科薬科大学）薬用植物園</div>       <div><b>所在地:</b> 宮城県仙台市</div>       <div><b>最寄駅:</b> 仙台市営地下鉄→徒歩</div>       <div><b>公開:</b> 平日9:00–16:30 / <b>週末:</b> 土日祝休 / <b>予約:</b> 要予約</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=東北薬科大学（現：東北医科薬科大学）薬用植物園 宮城県仙台市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_2ae421a0981d3acd46b2bbd4788ddada.setContent(html_f118d087789c9397befd2a430e966e38);
        

        marker_e0114f714ed64de64f5dd9f69e4ade9f.bindPopup(popup_2ae421a0981d3acd46b2bbd4788ddada)
        ;

        
    
    
            marker_e0114f714ed64de64f5dd9f69e4ade9f.bindTooltip(
                `<div>
                     東北薬科大学（現：東北医科薬科大学）薬用植物園
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_7225decb109f1eefcadbdfcf2e6d57c4 = L.marker(
                [39.70361, 141.1525],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_c576c01a2acbdf52779c78f85db022d6 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_7225decb109f1eefcadbdfcf2e6d57c4.setIcon(icon_c576c01a2acbdf52779c78f85db022d6);
        
    
        var popup_ec095cb88de1bc382dc58cc0d90f2943 = L.popup({"maxWidth": 360});

        
            var html_c58fb5cf3d434c2fbd8da5be1f7a4dd8 = $(`<div id="html_c58fb5cf3d434c2fbd8da5be1f7a4dd8" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">岩手県立大学 フィールドセンター（薬草区）</div>       <div><b>所在地:</b> 岩手県滝沢市</div>       <div><b>最寄駅:</b> いわて銀河鉄道 厨川→バス</div>       <div><b>公開:</b> 平日9:00–17:00 / <b>週末:</b> 土日祝休 / <b>予約:</b> 要予約</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=岩手県立大学 フィールドセンター（薬草区） 岩手県滝沢市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_ec095cb88de1bc382dc58cc0d90f2943.setContent(html_c58fb5cf3d434c2fbd8da5be1f7a4dd8);
        

        marker_7225decb109f1eefcadbdfcf2e6d57c4.bindPopup(popup_ec095cb88de1bc382dc58cc0d90f2943)
        ;

        
    
    
            marker_7225decb109f1eefcadbdfcf2e6d57c4.bindTooltip(
                `<div>
                     岩手県立大学 フィールドセンター（薬草区）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_7a1d6311eea6b394b20308f9ba375b0e = L.marker(
                [40.82444, 140.74],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_cedbe12eaada5679d994fb03cdd5914e = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_7a1d6311eea6b394b20308f9ba375b0e.setIcon(icon_cedbe12eaada5679d994fb03cdd5914e);
        
    
        var popup_f1c3808804ce3f662bec8d909fd154b8 = L.popup({"maxWidth": 360});

        
            var html_9846c6fe9f98e75f3b4219bf085a70e6 = $(`<div id="html_9846c6fe9f98e75f3b4219bf085a70e6" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">弘前大学植物園（薬草・有用植物コーナー）</div>       <div><b>所在地:</b> 青森県弘前市</div>       <div><b>最寄駅:</b> 弘前駅→バス</div>       <div><b>公開:</b> 9:00–16:30（季節） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=弘前大学植物園（薬草・有用植物コーナー） 青森県弘前市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_f1c3808804ce3f662bec8d909fd154b8.setContent(html_9846c6fe9f98e75f3b4219bf085a70e6);
        

        marker_7a1d6311eea6b394b20308f9ba375b0e.bindPopup(popup_f1c3808804ce3f662bec8d909fd154b8)
        ;

        
    
    
            marker_7a1d6311eea6b394b20308f9ba375b0e.bindTooltip(
                `<div>
                     弘前大学植物園（薬草・有用植物コーナー）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_12621ef1780b0760d6087b0319f2c451 = L.marker(
                [35.68944, 139.69167],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_f6fe986ed7c45c26b87248ea148d03ed = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_12621ef1780b0760d6087b0319f2c451.setIcon(icon_f6fe986ed7c45c26b87248ea148d03ed);
        
    
        var popup_fd010edb662642ef00c04ec986d204e0 = L.popup({"maxWidth": 360});

        
            var html_922261b921002e02169a6cfc4952d9b8 = $(`<div id="html_922261b921002e02169a6cfc4952d9b8" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">明治薬科大学 薬用植物園</div>       <div><b>所在地:</b> 東京都清瀬市</div>       <div><b>最寄駅:</b> 西武池袋線 清瀬駅→バス</div>       <div><b>公開:</b> 平日9:00–17:00 / <b>週末:</b> 土日祝休 / <b>予約:</b> 要予約</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=明治薬科大学 薬用植物園 東京都清瀬市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_fd010edb662642ef00c04ec986d204e0.setContent(html_922261b921002e02169a6cfc4952d9b8);
        

        marker_12621ef1780b0760d6087b0319f2c451.bindPopup(popup_fd010edb662642ef00c04ec986d204e0)
        ;

        
    
    
            marker_12621ef1780b0760d6087b0319f2c451.bindTooltip(
                `<div>
                     明治薬科大学 薬用植物園
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_ec66d45c99a3b1e0027dea1d593bb306 = L.marker(
                [35.60472, 140.12333],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_fa8ea2729454bfeb7626deca483064c4 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_ec66d45c99a3b1e0027dea1d593bb306.setIcon(icon_fa8ea2729454bfeb7626deca483064c4);
        
    
        var popup_ac593f55eb49f88583c886dfc6dfbbae = L.popup({"maxWidth": 360});

        
            var html_1dbdb8e99d9009b12b9c8e0473264420 = $(`<div id="html_1dbdb8e99d9009b12b9c8e0473264420" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">日本大学 薬学部 薬用植物園</div>       <div><b>所在地:</b> 千葉県船橋市</div>       <div><b>最寄駅:</b> JR津田沼→バス</div>       <div><b>公開:</b> 平日9:00–17:00 / <b>週末:</b> 土日祝休 / <b>予約:</b> 要予約</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=日本大学 薬学部 薬用植物園 千葉県船橋市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_ac593f55eb49f88583c886dfc6dfbbae.setContent(html_1dbdb8e99d9009b12b9c8e0473264420);
        

        marker_ec66d45c99a3b1e0027dea1d593bb306.bindPopup(popup_ac593f55eb49f88583c886dfc6dfbbae)
        ;

        
    
    
            marker_ec66d45c99a3b1e0027dea1d593bb306.bindTooltip(
                `<div>
                     日本大学 薬学部 薬用植物園
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_35824bb1319877d674195aa2f6478770 = L.marker(
                [35.60472, 140.12333],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_526c5a33d67fc823fa574517303b020d = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_35824bb1319877d674195aa2f6478770.setIcon(icon_526c5a33d67fc823fa574517303b020d);
        
    
        var popup_d6bad5ada2963b36e76ddcf3613765c5 = L.popup({"maxWidth": 360});

        
            var html_f54668772132878627a59de821d5f13e = $(`<div id="html_f54668772132878627a59de821d5f13e" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">千葉大学 薬学系 薬用植物区</div>       <div><b>所在地:</b> 千葉県千葉市</div>       <div><b>最寄駅:</b> JR西千葉 徒歩</div>       <div><b>公開:</b> 平日9:00–17:00 / <b>週末:</b> 土日祝休 / <b>予約:</b> 要予約</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=千葉大学 薬学系 薬用植物区 千葉県千葉市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_d6bad5ada2963b36e76ddcf3613765c5.setContent(html_f54668772132878627a59de821d5f13e);
        

        marker_35824bb1319877d674195aa2f6478770.bindPopup(popup_d6bad5ada2963b36e76ddcf3613765c5)
        ;

        
    
    
            marker_35824bb1319877d674195aa2f6478770.bindTooltip(
                `<div>
                     千葉大学 薬学系 薬用植物区
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_bc343dbb9c6486ad739778249ac75751 = L.marker(
                [36.34139, 140.44667],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_ffd17c1fb058ad6203019857ad1844eb = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_bc343dbb9c6486ad739778249ac75751.setIcon(icon_ffd17c1fb058ad6203019857ad1844eb);
        
    
        var popup_6f04c998bcc6173ca840210b78e24659 = L.popup({"maxWidth": 360});

        
            var html_bf2a27ec75dc5981e724c1cf699106f9 = $(`<div id="html_bf2a27ec75dc5981e724c1cf699106f9" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">筑波実験植物園（Tsukuba Botanical Garden）薬用・有用区画</div>       <div><b>所在地:</b> 茨城県つくば市</div>       <div><b>最寄駅:</b> TXつくば→バス</div>       <div><b>公開:</b> 9:00–16:30（月休） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=筑波実験植物園（Tsukuba Botanical Garden）薬用・有用区画 茨城県つくば市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_6f04c998bcc6173ca840210b78e24659.setContent(html_bf2a27ec75dc5981e724c1cf699106f9);
        

        marker_bc343dbb9c6486ad739778249ac75751.bindPopup(popup_6f04c998bcc6173ca840210b78e24659)
        ;

        
    
    
            marker_bc343dbb9c6486ad739778249ac75751.bindTooltip(
                `<div>
                     筑波実験植物園（Tsukuba Botanical Garden）薬用・有用区画
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_e557fe5da63f3aa25a3bdb46ab8d4988 = L.marker(
                [36.39111, 139.06083],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_33002a8a1bf2885394a029a8c730a807 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "cadetblue", "prefix": "glyphicon"}
            );
            marker_e557fe5da63f3aa25a3bdb46ab8d4988.setIcon(icon_33002a8a1bf2885394a029a8c730a807);
        
    
        var popup_b314e9ac98ddee7f606ab1e3082df211 = L.popup({"maxWidth": 360});

        
            var html_563d339ee9d0213164fe5e2da75c5082 = $(`<div id="html_563d339ee9d0213164fe5e2da75c5082" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">ぐんまフラワーパーク（薬草・ハーブ）</div>       <div><b>所在地:</b> 群馬県前橋市</div>       <div><b>最寄駅:</b> 上毛電鉄 大胡→バス</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=ぐんまフラワーパーク（薬草・ハーブ） 群馬県前橋市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: その他</div>     </div>     </div>`)[0];
            popup_b314e9ac98ddee7f606ab1e3082df211.setContent(html_563d339ee9d0213164fe5e2da75c5082);
        

        marker_e557fe5da63f3aa25a3bdb46ab8d4988.bindPopup(popup_b314e9ac98ddee7f606ab1e3082df211)
        ;

        
    
    
            marker_e557fe5da63f3aa25a3bdb46ab8d4988.bindTooltip(
                `<div>
                     ぐんまフラワーパーク（薬草・ハーブ）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_44add251374684d8f00cf6a4d4278226 = L.marker(
                [36.56583, 139.88361],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_3b903c344e1783e20e5b38c6c66cad7c = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_44add251374684d8f00cf6a4d4278226.setIcon(icon_3b903c344e1783e20e5b38c6c66cad7c);
        
    
        var popup_dc6b5af430188d4ec6e1750c6b7bb9e8 = L.popup({"maxWidth": 360});

        
            var html_79360c00f36a88da7b1a15b9b356f1cf = $(`<div id="html_79360c00f36a88da7b1a15b9b356f1cf" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">栃木県中央公園（薬草コーナー）</div>       <div><b>所在地:</b> 栃木県宇都宮市</div>       <div><b>最寄駅:</b> 東武宇都宮 徒歩</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=栃木県中央公園（薬草コーナー） 栃木県宇都宮市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_dc6b5af430188d4ec6e1750c6b7bb9e8.setContent(html_79360c00f36a88da7b1a15b9b356f1cf);
        

        marker_44add251374684d8f00cf6a4d4278226.bindPopup(popup_dc6b5af430188d4ec6e1750c6b7bb9e8)
        ;

        
    
    
            marker_44add251374684d8f00cf6a4d4278226.bindTooltip(
                `<div>
                     栃木県中央公園（薬草コーナー）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_914338b732b70689df3772e9e6beeed8 = L.marker(
                [35.85694, 139.64889],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_cfae2dd348f6598a004b4057caefa026 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_914338b732b70689df3772e9e6beeed8.setIcon(icon_cfae2dd348f6598a004b4057caefa026);
        
    
        var popup_8039e1ea6542e5683d8f1bcd480ce9aa = L.popup({"maxWidth": 360});

        
            var html_3b81dc84c29d2b1e54f6cf05527966bb = $(`<div id="html_3b81dc84c29d2b1e54f6cf05527966bb" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">埼玉県こども動物自然公園 ハーブガーデン</div>       <div><b>所在地:</b> 埼玉県東松山市</div>       <div><b>最寄駅:</b> 東松山→バス</div>       <div><b>公開:</b> 9:30–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=埼玉県こども動物自然公園 ハーブガーデン 埼玉県東松山市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_8039e1ea6542e5683d8f1bcd480ce9aa.setContent(html_3b81dc84c29d2b1e54f6cf05527966bb);
        

        marker_914338b732b70689df3772e9e6beeed8.bindPopup(popup_8039e1ea6542e5683d8f1bcd480ce9aa)
        ;

        
    
    
            marker_914338b732b70689df3772e9e6beeed8.bindTooltip(
                `<div>
                     埼玉県こども動物自然公園 ハーブガーデン
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_9368e86f2f0530b8515ba523116f1d03 = L.marker(
                [35.44778, 139.6425],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_2483786572bac3997b12bc0bb1aaf3a8 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_9368e86f2f0530b8515ba523116f1d03.setIcon(icon_2483786572bac3997b12bc0bb1aaf3a8);
        
    
        var popup_19b04a408c2a50399bfbf93268a06bf8 = L.popup({"maxWidth": 360});

        
            var html_a9d33b7d559ec1e4990a7c3ef87e302b = $(`<div id="html_a9d33b7d559ec1e4990a7c3ef87e302b" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">神奈川県立フラワーセンター大船植物園（薬草・有用植物区）</div>       <div><b>所在地:</b> 神奈川県鎌倉市</div>       <div><b>最寄駅:</b> JR大船 徒歩16分</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=神奈川県立フラワーセンター大船植物園（薬草・有用植物区） 神奈川県鎌倉市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_19b04a408c2a50399bfbf93268a06bf8.setContent(html_a9d33b7d559ec1e4990a7c3ef87e302b);
        

        marker_9368e86f2f0530b8515ba523116f1d03.bindPopup(popup_19b04a408c2a50399bfbf93268a06bf8)
        ;

        
    
    
            marker_9368e86f2f0530b8515ba523116f1d03.bindTooltip(
                `<div>
                     神奈川県立フラワーセンター大船植物園（薬草・有用植物区）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_1b3102433648ee967c4a2b7f27449826 = L.marker(
                [37.90222, 139.02361],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_f2f391924f20bf69f196e2c5dc6cc098 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_1b3102433648ee967c4a2b7f27449826.setIcon(icon_f2f391924f20bf69f196e2c5dc6cc098);
        
    
        var popup_fa51767bf6ebf355b468209307dabd3e = L.popup({"maxWidth": 360});

        
            var html_64caa0c503ee73b83fdef9ffa1f2c607 = $(`<div id="html_64caa0c503ee73b83fdef9ffa1f2c607" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">新潟県立植物園（薬用・有用植物温室）</div>       <div><b>所在地:</b> 新潟県新潟市</div>       <div><b>最寄駅:</b> 新潟駅→バス</div>       <div><b>公開:</b> 9:30–16:30 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=新潟県立植物園（薬用・有用植物温室） 新潟県新潟市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_fa51767bf6ebf355b468209307dabd3e.setContent(html_64caa0c503ee73b83fdef9ffa1f2c607);
        

        marker_1b3102433648ee967c4a2b7f27449826.bindPopup(popup_fa51767bf6ebf355b468209307dabd3e)
        ;

        
    
    
            marker_1b3102433648ee967c4a2b7f27449826.bindTooltip(
                `<div>
                     新潟県立植物園（薬用・有用植物温室）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_3913777e9469d047b4594f5d62c03ef2 = L.marker(
                [37.90222, 139.02361],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_92e637521916d47176c686eb413478e9 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_3913777e9469d047b4594f5d62c03ef2.setIcon(icon_92e637521916d47176c686eb413478e9);
        
    
        var popup_f3794d9a10b83f5522aa6a09c3d9d0a3 = L.popup({"maxWidth": 360});

        
            var html_0ed934f297798a48ed1ec57ca5f5c12f = $(`<div id="html_0ed934f297798a48ed1ec57ca5f5c12f" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">長岡市 越後丘陵公園 ハーブ・薬草園</div>       <div><b>所在地:</b> 新潟県長岡市</div>       <div><b>最寄駅:</b> 長岡駅→バス</div>       <div><b>公開:</b> 9:30–17:00（季節） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=長岡市 越後丘陵公園 ハーブ・薬草園 新潟県長岡市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_f3794d9a10b83f5522aa6a09c3d9d0a3.setContent(html_0ed934f297798a48ed1ec57ca5f5c12f);
        

        marker_3913777e9469d047b4594f5d62c03ef2.bindPopup(popup_f3794d9a10b83f5522aa6a09c3d9d0a3)
        ;

        
    
    
            marker_3913777e9469d047b4594f5d62c03ef2.bindTooltip(
                `<div>
                     長岡市 越後丘陵公園 ハーブ・薬草園
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_edc398227f654652d3c7a3c9d2de35a9 = L.marker(
                [36.65139, 138.18111],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_162cdfd08c4d02aa43d4372c7e962340 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_edc398227f654652d3c7a3c9d2de35a9.setIcon(icon_162cdfd08c4d02aa43d4372c7e962340);
        
    
        var popup_2715b11124d8a02c424132d5d1ec9124 = L.popup({"maxWidth": 360});

        
            var html_4aca13a7b84182416b2c0f33bb833799 = $(`<div id="html_4aca13a7b84182416b2c0f33bb833799" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">長野県 薬草の里公園（池田町）</div>       <div><b>所在地:</b> 長野県池田町</div>       <div><b>最寄駅:</b> 信濃松川→バス</div>       <div><b>公開:</b> 9:00–17:00（季節） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=長野県 薬草の里公園（池田町） 長野県池田町" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_2715b11124d8a02c424132d5d1ec9124.setContent(html_4aca13a7b84182416b2c0f33bb833799);
        

        marker_edc398227f654652d3c7a3c9d2de35a9.bindPopup(popup_2715b11124d8a02c424132d5d1ec9124)
        ;

        
    
    
            marker_edc398227f654652d3c7a3c9d2de35a9.bindTooltip(
                `<div>
                     長野県 薬草の里公園（池田町）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_cea56ccc6410d4efc7b071d218fc6ef8 = L.marker(
                [35.66389, 138.56833],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_352d974d82136716726c9cf6209d17c9 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_cea56ccc6410d4efc7b071d218fc6ef8.setIcon(icon_352d974d82136716726c9cf6209d17c9);
        
    
        var popup_0dcf84e5ed9215cf76c318d246de5917 = L.popup({"maxWidth": 360});

        
            var html_cf73947a3807ce37646fe5255745583f = $(`<div id="html_cf73947a3807ce37646fe5255745583f" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">山梨県薬草園（身延町 薬草の森公園）</div>       <div><b>所在地:</b> 山梨県身延町</div>       <div><b>最寄駅:</b> 市川大門→バス</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=山梨県薬草園（身延町 薬草の森公園） 山梨県身延町" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_0dcf84e5ed9215cf76c318d246de5917.setContent(html_cf73947a3807ce37646fe5255745583f);
        

        marker_cea56ccc6410d4efc7b071d218fc6ef8.bindPopup(popup_0dcf84e5ed9215cf76c318d246de5917)
        ;

        
    
    
            marker_cea56ccc6410d4efc7b071d218fc6ef8.bindTooltip(
                `<div>
                     山梨県薬草園（身延町 薬草の森公園）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_b77bb840b77572bac067d31abed882a2 = L.marker(
                [36.59444, 136.62556],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_5a7292a0aa4d07d5311efe1d7fdafa0c = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_b77bb840b77572bac067d31abed882a2.setIcon(icon_5a7292a0aa4d07d5311efe1d7fdafa0c);
        
    
        var popup_1ad77b171887b694b97c727e2fc21a41 = L.popup({"maxWidth": 360});

        
            var html_c6700a168039c3ef735fecb0c06ad678 = $(`<div id="html_c6700a168039c3ef735fecb0c06ad678" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">石川県森林公園（薬草園）</div>       <div><b>所在地:</b> 石川県河北郡津幡町</div>       <div><b>最寄駅:</b> 津幡駅→バス/車</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=石川県森林公園（薬草園） 石川県河北郡津幡町" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_1ad77b171887b694b97c727e2fc21a41.setContent(html_c6700a168039c3ef735fecb0c06ad678);
        

        marker_b77bb840b77572bac067d31abed882a2.bindPopup(popup_1ad77b171887b694b97c727e2fc21a41)
        ;

        
    
    
            marker_b77bb840b77572bac067d31abed882a2.bindTooltip(
                `<div>
                     石川県森林公園（薬草園）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_4d30053724f2d4a0557fc17c7bc1fb55 = L.marker(
                [36.06528, 136.22194],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_c46f646c6ff1152ccaf949e7f6932d9e = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_4d30053724f2d4a0557fc17c7bc1fb55.setIcon(icon_c46f646c6ff1152ccaf949e7f6932d9e);
        
    
        var popup_3ce34f78ec61316d3d21b7c9108148ef = L.popup({"maxWidth": 360});

        
            var html_9ac79c392d2f7a740c5a5625bbfead81 = $(`<div id="html_9ac79c392d2f7a740c5a5625bbfead81" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">福井県総合グリーンセンター（薬草・有用植物区）</div>       <div><b>所在地:</b> 福井県坂井市</div>       <div><b>最寄駅:</b> 丸岡駅→車</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=福井県総合グリーンセンター（薬草・有用植物区） 福井県坂井市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_3ce34f78ec61316d3d21b7c9108148ef.setContent(html_9ac79c392d2f7a740c5a5625bbfead81);
        

        marker_4d30053724f2d4a0557fc17c7bc1fb55.bindPopup(popup_3ce34f78ec61316d3d21b7c9108148ef)
        ;

        
    
    
            marker_4d30053724f2d4a0557fc17c7bc1fb55.bindTooltip(
                `<div>
                     福井県総合グリーンセンター（薬草・有用植物区）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_46e369e0ec030698302603ecec6da9e2 = L.marker(
                [34.97694, 138.38306],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_598c29d3e20152efb6a44d7cf779fa90 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_46e369e0ec030698302603ecec6da9e2.setIcon(icon_598c29d3e20152efb6a44d7cf779fa90);
        
    
        var popup_8f566a10f0146d3a50828a0e3fd9c85f = L.popup({"maxWidth": 360});

        
            var html_c6cb5304fe488eff1ca925d519ed121a = $(`<div id="html_c6cb5304fe488eff1ca925d519ed121a" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">静岡県立森林公園 ビジターセンター（薬草観察エリア）</div>       <div><b>所在地:</b> 静岡県浜松市</div>       <div><b>最寄駅:</b> 遠州鉄道 さぎの宮→バス</div>       <div><b>公開:</b> 9:00–16:30 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=静岡県立森林公園 ビジターセンター（薬草観察エリア） 静岡県浜松市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_8f566a10f0146d3a50828a0e3fd9c85f.setContent(html_c6cb5304fe488eff1ca925d519ed121a);
        

        marker_46e369e0ec030698302603ecec6da9e2.bindPopup(popup_8f566a10f0146d3a50828a0e3fd9c85f)
        ;

        
    
    
            marker_46e369e0ec030698302603ecec6da9e2.bindTooltip(
                `<div>
                     静岡県立森林公園 ビジターセンター（薬草観察エリア）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_dfe07c90a7b03f58d24716c3dbb44a91 = L.marker(
                [34.97694, 138.38306],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_ecced74456f5b70ddce29e413daaa644 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_dfe07c90a7b03f58d24716c3dbb44a91.setIcon(icon_ecced74456f5b70ddce29e413daaa644);
        
    
        var popup_7a705c9428fa65caeb3e8a5d0a456175 = L.popup({"maxWidth": 360});

        
            var html_41281de62361fb5883430883327579b9 = $(`<div id="html_41281de62361fb5883430883327579b9" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">伊豆シャボテン動物公園 ボタニカル（薬用・ハーブ）</div>       <div><b>所在地:</b> 静岡県伊東市</div>       <div><b>最寄駅:</b> 伊豆高原→バス</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=伊豆シャボテン動物公園 ボタニカル（薬用・ハーブ） 静岡県伊東市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_7a705c9428fa65caeb3e8a5d0a456175.setContent(html_41281de62361fb5883430883327579b9);
        

        marker_dfe07c90a7b03f58d24716c3dbb44a91.bindPopup(popup_7a705c9428fa65caeb3e8a5d0a456175)
        ;

        
    
    
            marker_dfe07c90a7b03f58d24716c3dbb44a91.bindTooltip(
                `<div>
                     伊豆シャボテン動物公園 ボタニカル（薬用・ハーブ）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_d665c84ad717495990303b7bbf4722ac = L.marker(
                [34.73028, 136.50861],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_be55caa95628a2ca6b5f10e12414b215 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "cadetblue", "prefix": "glyphicon"}
            );
            marker_d665c84ad717495990303b7bbf4722ac.setIcon(icon_be55caa95628a2ca6b5f10e12414b215);
        
    
        var popup_749087c5f15214d1fea722f184e6eb7c = L.popup({"maxWidth": 360});

        
            var html_4a2bbc4262574a8d9d2b533d0927f0a6 = $(`<div id="html_4a2bbc4262574a8d9d2b533d0927f0a6" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">三重県多気町 薬草の駅（栽培展示）</div>       <div><b>所在地:</b> 三重県多気町</div>       <div><b>最寄駅:</b> 相可駅→車</div>       <div><b>公開:</b> 10:00–16:00（季節） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=三重県多気町 薬草の駅（栽培展示） 三重県多気町" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: その他</div>     </div>     </div>`)[0];
            popup_749087c5f15214d1fea722f184e6eb7c.setContent(html_4a2bbc4262574a8d9d2b533d0927f0a6);
        

        marker_d665c84ad717495990303b7bbf4722ac.bindPopup(popup_749087c5f15214d1fea722f184e6eb7c)
        ;

        
    
    
            marker_d665c84ad717495990303b7bbf4722ac.bindTooltip(
                `<div>
                     三重県多気町 薬草の駅（栽培展示）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_88c1a20542fa0580366da642eaaaffbf = L.marker(
                [34.97694, 138.38306],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_d9938810cf302367e6875cb0c2cd2162 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "cadetblue", "prefix": "glyphicon"}
            );
            marker_88c1a20542fa0580366da642eaaaffbf.setIcon(icon_d9938810cf302367e6875cb0c2cd2162);
        
    
        var popup_602fe4b7b6215dd3feb17f9d4e2f3916 = L.popup({"maxWidth": 360});

        
            var html_6889f4afc85afbf22e3f608995916ee7 = $(`<div id="html_6889f4afc85afbf22e3f608995916ee7" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">浜松薬草園（民間・見学型）</div>       <div><b>所在地:</b> 静岡県浜松市</div>       <div><b>最寄駅:</b> 浜松駅→バス</div>       <div><b>公開:</b> 要確認 / <b>週末:</b> 土日祝要確認 / <b>予約:</b> 要確認</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=浜松薬草園（民間・見学型） 静岡県浜松市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: その他</div>     </div>     </div>`)[0];
            popup_602fe4b7b6215dd3feb17f9d4e2f3916.setContent(html_6889f4afc85afbf22e3f608995916ee7);
        

        marker_88c1a20542fa0580366da642eaaaffbf.bindPopup(popup_602fe4b7b6215dd3feb17f9d4e2f3916)
        ;

        
    
    
            marker_88c1a20542fa0580366da642eaaaffbf.bindTooltip(
                `<div>
                     浜松薬草園（民間・見学型）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_9d04e3918ccf5d796696c9f5c8a69d02 = L.marker(
                [34.68528, 135.83278],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_fa07555e7c37705ff2c66fc680fb8d38 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_9d04e3918ccf5d796696c9f5c8a69d02.setIcon(icon_fa07555e7c37705ff2c66fc680fb8d38);
        
    
        var popup_6d5eb4fe48e9ce959e7efa55aec84f0b = L.popup({"maxWidth": 360});

        
            var html_cfe6c8eb60e23bb7692753610ae4cf7f = $(`<div id="html_cfe6c8eb60e23bb7692753610ae4cf7f" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">奈良県立民俗博物館（薬草展示）</div>       <div><b>所在地:</b> 奈良県大和郡山市</div>       <div><b>最寄駅:</b> 近鉄郡山 徒歩</div>       <div><b>公開:</b> 9:00–17:00（月休） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=奈良県立民俗博物館（薬草展示） 奈良県大和郡山市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_6d5eb4fe48e9ce959e7efa55aec84f0b.setContent(html_cfe6c8eb60e23bb7692753610ae4cf7f);
        

        marker_9d04e3918ccf5d796696c9f5c8a69d02.bindPopup(popup_6d5eb4fe48e9ce959e7efa55aec84f0b)
        ;

        
    
    
            marker_9d04e3918ccf5d796696c9f5c8a69d02.bindTooltip(
                `<div>
                     奈良県立民俗博物館（薬草展示）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_aad19ac217c60ef3896bf11cef083c47 = L.marker(
                [34.22611, 135.1675],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_bbf77d04d1159ea3340ed9285a290519 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_aad19ac217c60ef3896bf11cef083c47.setIcon(icon_bbf77d04d1159ea3340ed9285a290519);
        
    
        var popup_822959c802e474ad6332e291802e3dab = L.popup({"maxWidth": 360});

        
            var html_8b790e298c3f7462cafcce524af2f5d9 = $(`<div id="html_8b790e298c3f7462cafcce524af2f5d9" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">和歌山県薬用植物園（仮称：薬草ゾーン／植物公園内）</div>       <div><b>所在地:</b> 和歌山県和歌山市</div>       <div><b>最寄駅:</b> 和歌山駅→バス</div>       <div><b>公開:</b> 要確認 / <b>週末:</b> 土日祝OK / <b>予約:</b> 要確認</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=和歌山県薬用植物園（仮称：薬草ゾーン／植物公園内） 和歌山県和歌山市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_822959c802e474ad6332e291802e3dab.setContent(html_8b790e298c3f7462cafcce524af2f5d9);
        

        marker_aad19ac217c60ef3896bf11cef083c47.bindPopup(popup_822959c802e474ad6332e291802e3dab)
        ;

        
    
    
            marker_aad19ac217c60ef3896bf11cef083c47.bindTooltip(
                `<div>
                     和歌山県薬用植物園（仮称：薬草ゾーン／植物公園内）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_e9ae7569b8d0bcc932b2a0599de6c628 = L.marker(
                [34.68639, 135.52],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_6cc702810b076570e7857c874c214438 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_e9ae7569b8d0bcc932b2a0599de6c628.setIcon(icon_6cc702810b076570e7857c874c214438);
        
    
        var popup_afda4dba027f92f9da28b8140d45dc68 = L.popup({"maxWidth": 360});

        
            var html_12a6a7f4669cde9c345273b5ea71f708 = $(`<div id="html_12a6a7f4669cde9c345273b5ea71f708" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">大阪市立咲くやこの花館（薬用・有用植物）</div>       <div><b>所在地:</b> 大阪府大阪市</div>       <div><b>最寄駅:</b> 地下鉄 鶴見緑地 徒歩</div>       <div><b>公開:</b> 10:00–17:00（月休） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=大阪市立咲くやこの花館（薬用・有用植物） 大阪府大阪市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_afda4dba027f92f9da28b8140d45dc68.setContent(html_12a6a7f4669cde9c345273b5ea71f708);
        

        marker_e9ae7569b8d0bcc932b2a0599de6c628.bindPopup(popup_afda4dba027f92f9da28b8140d45dc68)
        ;

        
    
    
            marker_e9ae7569b8d0bcc932b2a0599de6c628.bindTooltip(
                `<div>
                     大阪市立咲くやこの花館（薬用・有用植物）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_b7abfebdfdaa033f9546926cbe97e77a = L.marker(
                [35.02139, 135.75556],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_1fa5c7ff3242c9bcf1437a25eb4d1a7b = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_b7abfebdfdaa033f9546926cbe97e77a.setIcon(icon_1fa5c7ff3242c9bcf1437a25eb4d1a7b);
        
    
        var popup_d6754fe2815ae64d03efb95fc6e9ec8b = L.popup({"maxWidth": 360});

        
            var html_9bd161f1d800b1090bc8e7bc4b4617d5 = $(`<div id="html_9bd161f1d800b1090bc8e7bc4b4617d5" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">京都市 梅小路公園 朱雀の庭（薬草・和ハーブ）</div>       <div><b>所在地:</b> 京都府京都市</div>       <div><b>最寄駅:</b> JR梅小路京都西 徒歩</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=京都市 梅小路公園 朱雀の庭（薬草・和ハーブ） 京都府京都市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_d6754fe2815ae64d03efb95fc6e9ec8b.setContent(html_9bd161f1d800b1090bc8e7bc4b4617d5);
        

        marker_b7abfebdfdaa033f9546926cbe97e77a.bindPopup(popup_d6754fe2815ae64d03efb95fc6e9ec8b)
        ;

        
    
    
            marker_b7abfebdfdaa033f9546926cbe97e77a.bindTooltip(
                `<div>
                     京都市 梅小路公園 朱雀の庭（薬草・和ハーブ）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_a11192f235102dc2d2b28a18c1460da2 = L.marker(
                [34.69139, 135.18306],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_80e07eeda05ee18040e89248bb447dc6 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_a11192f235102dc2d2b28a18c1460da2.setIcon(icon_80e07eeda05ee18040e89248bb447dc6);
        
    
        var popup_0bc5bca637a53d792918642fc2aafbf9 = L.popup({"maxWidth": 360});

        
            var html_e2891664595a5f4a970019e0e09c971d = $(`<div id="html_e2891664595a5f4a970019e0e09c971d" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">兵庫県立フラワーセンター（薬用・有用植物）</div>       <div><b>所在地:</b> 兵庫県加西市</div>       <div><b>最寄駅:</b> 北条鉄道 北条町→バス</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=兵庫県立フラワーセンター（薬用・有用植物） 兵庫県加西市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_0bc5bca637a53d792918642fc2aafbf9.setContent(html_e2891664595a5f4a970019e0e09c971d);
        

        marker_a11192f235102dc2d2b28a18c1460da2.bindPopup(popup_0bc5bca637a53d792918642fc2aafbf9)
        ;

        
    
    
            marker_a11192f235102dc2d2b28a18c1460da2.bindTooltip(
                `<div>
                     兵庫県立フラワーセンター（薬用・有用植物）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_992ac666826903783d58c3a2efeb9306 = L.marker(
                [35.47222, 133.05056],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_d94aa148c1f596616d5da50dc48fb6a0 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_992ac666826903783d58c3a2efeb9306.setIcon(icon_d94aa148c1f596616d5da50dc48fb6a0);
        
    
        var popup_a3557f274bbc4c1183ecfc06e32bd97a = L.popup({"maxWidth": 360});

        
            var html_ec1432ca42737a723215972b6110ad01 = $(`<div id="html_ec1432ca42737a723215972b6110ad01" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">島根県立三瓶自然館 サヒメル（薬草展示）</div>       <div><b>所在地:</b> 島根県大田市</div>       <div><b>最寄駅:</b> 大田市駅→バス</div>       <div><b>公開:</b> 9:00–17:00（火休） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=島根県立三瓶自然館 サヒメル（薬草展示） 島根県大田市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_a3557f274bbc4c1183ecfc06e32bd97a.setContent(html_ec1432ca42737a723215972b6110ad01);
        

        marker_992ac666826903783d58c3a2efeb9306.bindPopup(popup_a3557f274bbc4c1183ecfc06e32bd97a)
        ;

        
    
    
            marker_992ac666826903783d58c3a2efeb9306.bindTooltip(
                `<div>
                     島根県立三瓶自然館 サヒメル（薬草展示）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_7137e5fc55b37fd898caccfbe67f4c68 = L.marker(
                [35.47222, 133.05056],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_f902d259daa473d91a5eb65c3e144f69 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "cadetblue", "prefix": "glyphicon"}
            );
            marker_7137e5fc55b37fd898caccfbe67f4c68.setIcon(icon_f902d259daa473d91a5eb65c3e144f69);
        
    
        var popup_95112360945b07b25eee7e7cc1920cfd = L.popup({"maxWidth": 360});

        
            var html_6df733da258904e8e99b0088773cd335 = $(`<div id="html_6df733da258904e8e99b0088773cd335" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">出雲かんべの里（薬草園）</div>       <div><b>所在地:</b> 島根県松江市</div>       <div><b>最寄駅:</b> 松江駅→バス</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=出雲かんべの里（薬草園） 島根県松江市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: その他</div>     </div>     </div>`)[0];
            popup_95112360945b07b25eee7e7cc1920cfd.setContent(html_6df733da258904e8e99b0088773cd335);
        

        marker_7137e5fc55b37fd898caccfbe67f4c68.bindPopup(popup_95112360945b07b25eee7e7cc1920cfd)
        ;

        
    
    
            marker_7137e5fc55b37fd898caccfbe67f4c68.bindTooltip(
                `<div>
                     出雲かんべの里（薬草園）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_a6192cf5779efd9e632622d819b0de40 = L.marker(
                [34.66167, 133.935],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_104b62cb7d6a2412690140c54c9dcf2a = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_a6192cf5779efd9e632622d819b0de40.setIcon(icon_104b62cb7d6a2412690140c54c9dcf2a);
        
    
        var popup_968b1232a4a2df3466147f1646f3edc3 = L.popup({"maxWidth": 360});

        
            var html_5c9c9c2ef9a9d6b419ef48cb7c1825db = $(`<div id="html_5c9c9c2ef9a9d6b419ef48cb7c1825db" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">岡山県自然保護センター（薬草観察路）</div>       <div><b>所在地:</b> 岡山県和気町</div>       <div><b>最寄駅:</b> 和気駅→バス</div>       <div><b>公開:</b> 9:00–16:30（月休） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=岡山県自然保護センター（薬草観察路） 岡山県和気町" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_968b1232a4a2df3466147f1646f3edc3.setContent(html_5c9c9c2ef9a9d6b419ef48cb7c1825db);
        

        marker_a6192cf5779efd9e632622d819b0de40.bindPopup(popup_968b1232a4a2df3466147f1646f3edc3)
        ;

        
    
    
            marker_a6192cf5779efd9e632622d819b0de40.bindTooltip(
                `<div>
                     岡山県自然保護センター（薬草観察路）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_92099d9e403d03f7c2fd05c0d840d8ff = L.marker(
                [34.39639, 132.45944],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_157617eb964a23eba283132649922e7b = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_92099d9e403d03f7c2fd05c0d840d8ff.setIcon(icon_157617eb964a23eba283132649922e7b);
        
    
        var popup_8a2180d78827a0dbfa70db4d6d75ec9f = L.popup({"maxWidth": 360});

        
            var html_d44b34b443b005f7c06eca6d0ae564ed = $(`<div id="html_d44b34b443b005f7c06eca6d0ae564ed" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">広島市植物公園（薬用・有用）</div>       <div><b>所在地:</b> 広島県広島市</div>       <div><b>最寄駅:</b> 五日市駅→バス</div>       <div><b>公開:</b> 9:00–16:30 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=広島市植物公園（薬用・有用） 広島県広島市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_8a2180d78827a0dbfa70db4d6d75ec9f.setContent(html_d44b34b443b005f7c06eca6d0ae564ed);
        

        marker_92099d9e403d03f7c2fd05c0d840d8ff.bindPopup(popup_8a2180d78827a0dbfa70db4d6d75ec9f)
        ;

        
    
    
            marker_92099d9e403d03f7c2fd05c0d840d8ff.bindTooltip(
                `<div>
                     広島市植物公園（薬用・有用）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_95ff6f4784799aaf6b33f5842e54f566 = L.marker(
                [34.18583, 131.47139],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_7c2d3b6cb7a4b30711c8858c4c939c95 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_95ff6f4784799aaf6b33f5842e54f566.setIcon(icon_7c2d3b6cb7a4b30711c8858c4c939c95);
        
    
        var popup_a76c0cb6ea936670b8468385acdcceef = L.popup({"maxWidth": 360});

        
            var html_7b3702128d6871bb105d6a706405feb3 = $(`<div id="html_7b3702128d6871bb105d6a706405feb3" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">山口きらら博記念公園（ハーブ・薬用区画）</div>       <div><b>所在地:</b> 山口県山口市</div>       <div><b>最寄駅:</b> 阿知須駅 徒歩</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=山口きらら博記念公園（ハーブ・薬用区画） 山口県山口市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_a76c0cb6ea936670b8468385acdcceef.setContent(html_7b3702128d6871bb105d6a706405feb3);
        

        marker_95ff6f4784799aaf6b33f5842e54f566.bindPopup(popup_a76c0cb6ea936670b8468385acdcceef)
        ;

        
    
    
            marker_95ff6f4784799aaf6b33f5842e54f566.bindTooltip(
                `<div>
                     山口きらら博記念公園（ハーブ・薬用区画）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_4373484668c812477b77bf266561704f = L.marker(
                [34.06583, 134.55944],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_854d04c9b788232e05dfc715b73279ea = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_4373484668c812477b77bf266561704f.setIcon(icon_854d04c9b788232e05dfc715b73279ea);
        
    
        var popup_e032ac3e8b691e6d9cea66a8003a1114 = L.popup({"maxWidth": 360});

        
            var html_da9443b25bc1f8c2b990e6b31ea608d8 = $(`<div id="html_da9443b25bc1f8c2b990e6b31ea608d8" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">徳島県立文化の森総合公園（薬草・ハーブ展示）</div>       <div><b>所在地:</b> 徳島県徳島市</div>       <div><b>最寄駅:</b> 徳島駅→バス</div>       <div><b>公開:</b> 9:30–17:00（月休） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=徳島県立文化の森総合公園（薬草・ハーブ展示） 徳島県徳島市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_e032ac3e8b691e6d9cea66a8003a1114.setContent(html_da9443b25bc1f8c2b990e6b31ea608d8);
        

        marker_4373484668c812477b77bf266561704f.bindPopup(popup_e032ac3e8b691e6d9cea66a8003a1114)
        ;

        
    
    
            marker_4373484668c812477b77bf266561704f.bindTooltip(
                `<div>
                     徳島県立文化の森総合公園（薬草・ハーブ展示）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_88d370d8c04c3237e638f79760ea1720 = L.marker(
                [34.34028, 134.04333],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_be63852eb704dfa67290397df719a5b3 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_88d370d8c04c3237e638f79760ea1720.setIcon(icon_be63852eb704dfa67290397df719a5b3);
        
    
        var popup_e16acf3615d510b49cc567ec3133a5f0 = L.popup({"maxWidth": 360});

        
            var html_350725ac44a664b3c953dbe4f30e56cf = $(`<div id="html_350725ac44a664b3c953dbe4f30e56cf" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">香川県満濃公園 ハーブガーデン</div>       <div><b>所在地:</b> 香川県まんのう町</div>       <div><b>最寄駅:</b> 琴電 岡田→バス</div>       <div><b>公開:</b> 9:30–17:00（季節） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=香川県満濃公園 ハーブガーデン 香川県まんのう町" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_e16acf3615d510b49cc567ec3133a5f0.setContent(html_350725ac44a664b3c953dbe4f30e56cf);
        

        marker_88d370d8c04c3237e638f79760ea1720.bindPopup(popup_e16acf3615d510b49cc567ec3133a5f0)
        ;

        
    
    
            marker_88d370d8c04c3237e638f79760ea1720.bindTooltip(
                `<div>
                     香川県満濃公園 ハーブガーデン
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_2441f029a699a5379f3835b3648cbb1b = L.marker(
                [33.84167, 132.76611],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_24d2b8b74e421fa55c2b73144ff772d1 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "cadetblue", "prefix": "glyphicon"}
            );
            marker_2441f029a699a5379f3835b3648cbb1b.setIcon(icon_24d2b8b74e421fa55c2b73144ff772d1);
        
    
        var popup_1995af019af166c0afe0452756cf6115 = L.popup({"maxWidth": 360});

        
            var html_082981c1dc1ae8369c8f061cae4f6f52 = $(`<div id="html_082981c1dc1ae8369c8f061cae4f6f52" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">愛媛県県民総合文化祭庭園（薬草・ハーブ）</div>       <div><b>所在地:</b> 愛媛県松山市</div>       <div><b>最寄駅:</b> 松山駅→バス</div>       <div><b>公開:</b> 要確認 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=愛媛県県民総合文化祭庭園（薬草・ハーブ） 愛媛県松山市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: その他</div>     </div>     </div>`)[0];
            popup_1995af019af166c0afe0452756cf6115.setContent(html_082981c1dc1ae8369c8f061cae4f6f52);
        

        marker_2441f029a699a5379f3835b3648cbb1b.bindPopup(popup_1995af019af166c0afe0452756cf6115)
        ;

        
    
    
            marker_2441f029a699a5379f3835b3648cbb1b.bindTooltip(
                `<div>
                     愛媛県県民総合文化祭庭園（薬草・ハーブ）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_526beecf72f03f0fff755613bf897fd5 = L.marker(
                [34.34028, 134.04333],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_689b99f074d4f330668fa0de119790e8 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_526beecf72f03f0fff755613bf897fd5.setIcon(icon_689b99f074d4f330668fa0de119790e8);
        
    
        var popup_600a5eef73b55f8932b7c81c76fd3ceb = L.popup({"maxWidth": 360});

        
            var html_bc1ec906488b3dbad5102aba64707314 = $(`<div id="html_bc1ec906488b3dbad5102aba64707314" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">高松市立中央公園（薬用植物コーナー）</div>       <div><b>所在地:</b> 香川県高松市</div>       <div><b>最寄駅:</b> 瓦町 徒歩</div>       <div><b>公開:</b> 常時 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=高松市立中央公園（薬用植物コーナー） 香川県高松市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_600a5eef73b55f8932b7c81c76fd3ceb.setContent(html_bc1ec906488b3dbad5102aba64707314);
        

        marker_526beecf72f03f0fff755613bf897fd5.bindPopup(popup_600a5eef73b55f8932b7c81c76fd3ceb)
        ;

        
    
    
            marker_526beecf72f03f0fff755613bf897fd5.bindTooltip(
                `<div>
                     高松市立中央公園（薬用植物コーナー）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_0457d936f244afbfeeb439f12fe107b4 = L.marker(
                [33.55972, 133.53111],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_a4dbd242dffa93f3864a5b3b3bf6bbe8 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_0457d936f244afbfeeb439f12fe107b4.setIcon(icon_a4dbd242dffa93f3864a5b3b3bf6bbe8);
        
    
        var popup_2cf227567d0060999f4ff2e7ac13b0c2 = L.popup({"maxWidth": 360});

        
            var html_f4b0012cb225d2eb2091778393f621c4 = $(`<div id="html_f4b0012cb225d2eb2091778393f621c4" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">高知県立のいち動物公園・ボタニカル（薬用・有用）</div>       <div><b>所在地:</b> 高知県香南市</div>       <div><b>最寄駅:</b> のいち駅 徒歩15分</div>       <div><b>公開:</b> 9:30–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=高知県立のいち動物公園・ボタニカル（薬用・有用） 高知県香南市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_2cf227567d0060999f4ff2e7ac13b0c2.setContent(html_f4b0012cb225d2eb2091778393f621c4);
        

        marker_0457d936f244afbfeeb439f12fe107b4.bindPopup(popup_2cf227567d0060999f4ff2e7ac13b0c2)
        ;

        
    
    
            marker_0457d936f244afbfeeb439f12fe107b4.bindTooltip(
                `<div>
                     高知県立のいち動物公園・ボタニカル（薬用・有用）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_1d7c4d51223d8de6cec99d1334628265 = L.marker(
                [33.60639, 130.41806],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_c78fa4e5443679cd79af36a17324ee67 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_1d7c4d51223d8de6cec99d1334628265.setIcon(icon_c78fa4e5443679cd79af36a17324ee67);
        
    
        var popup_22aec240aa73a064f2cc5256d9738527 = L.popup({"maxWidth": 360});

        
            var html_0a88df9d748f6910648f798d04f1156e = $(`<div id="html_0a88df9d748f6910648f798d04f1156e" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">九州大学 農学部附属 植物園（薬用区画）</div>       <div><b>所在地:</b> 福岡県福岡市</div>       <div><b>最寄駅:</b> 箱崎九大前 徒歩</div>       <div><b>公開:</b> 平日9:00–17:00 / <b>週末:</b> 土日祝休 / <b>予約:</b> 要予約</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=九州大学 農学部附属 植物園（薬用区画） 福岡県福岡市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_22aec240aa73a064f2cc5256d9738527.setContent(html_0a88df9d748f6910648f798d04f1156e);
        

        marker_1d7c4d51223d8de6cec99d1334628265.bindPopup(popup_22aec240aa73a064f2cc5256d9738527)
        ;

        
    
    
            marker_1d7c4d51223d8de6cec99d1334628265.bindTooltip(
                `<div>
                     九州大学 農学部附属 植物園（薬用区画）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_ff5bc5e4a47b4d27b5574eba00150443 = L.marker(
                [32.74472, 129.87361],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_d34231a62e4412cd24cf1e1c200106c2 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_ff5bc5e4a47b4d27b5574eba00150443.setIcon(icon_d34231a62e4412cd24cf1e1c200106c2);
        
    
        var popup_846e7e3b0c645a8b7ed4f041391031af = L.popup({"maxWidth": 360});

        
            var html_16120878868230eea3f6db39e0c24ba3 = $(`<div id="html_16120878868230eea3f6db39e0c24ba3" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">国立病院機構 長崎医療センター（薬草コーナー）</div>       <div><b>所在地:</b> 長崎県大村市</div>       <div><b>最寄駅:</b> 竹松駅→バス</div>       <div><b>公開:</b> 要確認 / <b>週末:</b> 土日祝要確認 / <b>予約:</b> 要確認</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=国立病院機構 長崎医療センター（薬草コーナー） 長崎県大村市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_846e7e3b0c645a8b7ed4f041391031af.setContent(html_16120878868230eea3f6db39e0c24ba3);
        

        marker_ff5bc5e4a47b4d27b5574eba00150443.bindPopup(popup_846e7e3b0c645a8b7ed4f041391031af)
        ;

        
    
    
            marker_ff5bc5e4a47b4d27b5574eba00150443.bindTooltip(
                `<div>
                     国立病院機構 長崎医療センター（薬草コーナー）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_0e83a6fe29203841bf14f4e4fd143c1e = L.marker(
                [33.24944, 130.29889],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_d6b56ea2cc09bc3dc99dcebdb79a6d78 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_0e83a6fe29203841bf14f4e4fd143c1e.setIcon(icon_d6b56ea2cc09bc3dc99dcebdb79a6d78);
        
    
        var popup_c0fcc821fa07fa608aec38be68b37127 = L.popup({"maxWidth": 360});

        
            var html_8950c6d17c16dbf328a3e6472a98a62b = $(`<div id="html_8950c6d17c16dbf328a3e6472a98a62b" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">佐賀県立森林公園（薬草観察路）</div>       <div><b>所在地:</b> 佐賀県佐賀市</div>       <div><b>最寄駅:</b> 佐賀駅→バス</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=佐賀県立森林公園（薬草観察路） 佐賀県佐賀市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_c0fcc821fa07fa608aec38be68b37127.setContent(html_8950c6d17c16dbf328a3e6472a98a62b);
        

        marker_0e83a6fe29203841bf14f4e4fd143c1e.bindPopup(popup_c0fcc821fa07fa608aec38be68b37127)
        ;

        
    
    
            marker_0e83a6fe29203841bf14f4e4fd143c1e.bindTooltip(
                `<div>
                     佐賀県立森林公園（薬草観察路）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_6e62d89cca3ea6e88311dec2e53f8fa8 = L.marker(
                [32.78972, 130.74167],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_93b72f41d6cfd71658407b6fa7300c83 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_6e62d89cca3ea6e88311dec2e53f8fa8.setIcon(icon_93b72f41d6cfd71658407b6fa7300c83);
        
    
        var popup_8e98b4bea3c5903d98bda8e8b69525ee = L.popup({"maxWidth": 360});

        
            var html_d1882155fd2d3e22010403a9e0613251 = $(`<div id="html_d1882155fd2d3e22010403a9e0613251" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">熊本県立大学 周辺フィールド（薬草観察）</div>       <div><b>所在地:</b> 熊本県熊本市</div>       <div><b>最寄駅:</b> 健軍町→バス</div>       <div><b>公開:</b> 要確認 / <b>週末:</b> 土日祝要確認 / <b>予約:</b> 要確認</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=熊本県立大学 周辺フィールド（薬草観察） 熊本県熊本市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_8e98b4bea3c5903d98bda8e8b69525ee.setContent(html_d1882155fd2d3e22010403a9e0613251);
        

        marker_6e62d89cca3ea6e88311dec2e53f8fa8.bindPopup(popup_8e98b4bea3c5903d98bda8e8b69525ee)
        ;

        
    
    
            marker_6e62d89cca3ea6e88311dec2e53f8fa8.bindTooltip(
                `<div>
                     熊本県立大学 周辺フィールド（薬草観察）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_8f58ee6f550667af59603520455086ba = L.marker(
                [33.23806, 131.6125],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_8f9e0219d88d749b21c5ea33ea968f2a = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_8f58ee6f550667af59603520455086ba.setIcon(icon_8f9e0219d88d749b21c5ea33ea968f2a);
        
    
        var popup_c6aaaa5c6e3009846b8c6f2d5f2fe643 = L.popup({"maxWidth": 360});

        
            var html_75d022faebbbd31896eb1700de0cfc7f = $(`<div id="html_75d022faebbbd31896eb1700de0cfc7f" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">大分農業文化公園 ハーブ園</div>       <div><b>所在地:</b> 大分県杵築市</div>       <div><b>最寄駅:</b> 日出駅→バス</div>       <div><b>公開:</b> 9:30–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=大分農業文化公園 ハーブ園 大分県杵築市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_c6aaaa5c6e3009846b8c6f2d5f2fe643.setContent(html_75d022faebbbd31896eb1700de0cfc7f);
        

        marker_8f58ee6f550667af59603520455086ba.bindPopup(popup_c6aaaa5c6e3009846b8c6f2d5f2fe643)
        ;

        
    
    
            marker_8f58ee6f550667af59603520455086ba.bindTooltip(
                `<div>
                     大分農業文化公園 ハーブ園
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_5e75e2a2b9ebce6bfd9977ac08f4b602 = L.marker(
                [31.91111, 131.42389],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_a8a24aafe662a4787b5b775db8e031dc = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "cadetblue", "prefix": "glyphicon"}
            );
            marker_5e75e2a2b9ebce6bfd9977ac08f4b602.setIcon(icon_a8a24aafe662a4787b5b775db8e031dc);
        
    
        var popup_c633b423b62507d8767dbd1472e6ad09 = L.popup({"maxWidth": 360});

        
            var html_53af899f9873374609e5eec4e9495a14 = $(`<div id="html_53af899f9873374609e5eec4e9495a14" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">宮崎県こどもの国 ボタニカル（薬草・ハーブ）</div>       <div><b>所在地:</b> 宮崎県宮崎市</div>       <div><b>最寄駅:</b> 青島駅 徒歩5分</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=宮崎県こどもの国 ボタニカル（薬草・ハーブ） 宮崎県宮崎市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: その他</div>     </div>     </div>`)[0];
            popup_c633b423b62507d8767dbd1472e6ad09.setContent(html_53af899f9873374609e5eec4e9495a14);
        

        marker_5e75e2a2b9ebce6bfd9977ac08f4b602.bindPopup(popup_c633b423b62507d8767dbd1472e6ad09)
        ;

        
    
    
            marker_5e75e2a2b9ebce6bfd9977ac08f4b602.bindTooltip(
                `<div>
                     宮崎県こどもの国 ボタニカル（薬草・ハーブ）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_7418c901df32a42991286cb32a4ccd89 = L.marker(
                [31.56028, 130.55806],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_c98c7c51b85645730d2f5ff81f854bb8 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_7418c901df32a42991286cb32a4ccd89.setIcon(icon_c98c7c51b85645730d2f5ff81f854bb8);
        
    
        var popup_fe54086cb18b2e134c089d0aa5bec4da = L.popup({"maxWidth": 360});

        
            var html_4507db3b38902827f9eda8d5bdb3b9e3 = $(`<div id="html_4507db3b38902827f9eda8d5bdb3b9e3" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">鹿児島県 かごしま健康の森公園（薬草観察園）</div>       <div><b>所在地:</b> 鹿児島県鹿児島市</div>       <div><b>最寄駅:</b> 鹿児島中央→バス</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=鹿児島県 かごしま健康の森公園（薬草観察園） 鹿児島県鹿児島市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_fe54086cb18b2e134c089d0aa5bec4da.setContent(html_4507db3b38902827f9eda8d5bdb3b9e3);
        

        marker_7418c901df32a42991286cb32a4ccd89.bindPopup(popup_fe54086cb18b2e134c089d0aa5bec4da)
        ;

        
    
    
            marker_7418c901df32a42991286cb32a4ccd89.bindTooltip(
                `<div>
                     鹿児島県 かごしま健康の森公園（薬草観察園）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_d54049aa446c4f8c82acd83dac5fef0c = L.marker(
                [26.2125, 127.68111],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_d0ded11818b6b4b38e64b132cddbc54e = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_d54049aa446c4f8c82acd83dac5fef0c.setIcon(icon_d0ded11818b6b4b38e64b132cddbc54e);
        
    
        var popup_03469cd94e9bd232339ef0a1118126c4 = L.popup({"maxWidth": 360});

        
            var html_bf1c8be32633a42f3f73317ca533630a = $(`<div id="html_bf1c8be32633a42f3f73317ca533630a" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">沖縄県立博物館・美術館（琉球薬草展示）</div>       <div><b>所在地:</b> 沖縄県那覇市</div>       <div><b>最寄駅:</b> おもろまち 徒歩10分</div>       <div><b>公開:</b> 9:00–18:00（月休） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=沖縄県立博物館・美術館（琉球薬草展示） 沖縄県那覇市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_03469cd94e9bd232339ef0a1118126c4.setContent(html_bf1c8be32633a42f3f73317ca533630a);
        

        marker_d54049aa446c4f8c82acd83dac5fef0c.bindPopup(popup_03469cd94e9bd232339ef0a1118126c4)
        ;

        
    
    
            marker_d54049aa446c4f8c82acd83dac5fef0c.bindTooltip(
                `<div>
                     沖縄県立博物館・美術館（琉球薬草展示）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_439c2798ebbbecde5971c0f5dcedf9cb = L.marker(
                [26.2125, 127.68111],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_5d2e1ee3e72c228b0e05621185d9e1a8 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "cadetblue", "prefix": "glyphicon"}
            );
            marker_439c2798ebbbecde5971c0f5dcedf9cb.setIcon(icon_5d2e1ee3e72c228b0e05621185d9e1a8);
        
    
        var popup_4b5d25a5b14184b8fa0e055f71a3c8b4 = L.popup({"maxWidth": 360});

        
            var html_a3049224ee344638e1a27177f4888503 = $(`<div id="html_a3049224ee344638e1a27177f4888503" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">東南植物楽園（薬用・有用植物）</div>       <div><b>所在地:</b> 沖縄県沖縄市</div>       <div><b>最寄駅:</b> てだこ浦西→車</div>       <div><b>公開:</b> 9:00–18:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=東南植物楽園（薬用・有用植物） 沖縄県沖縄市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: その他</div>     </div>     </div>`)[0];
            popup_4b5d25a5b14184b8fa0e055f71a3c8b4.setContent(html_a3049224ee344638e1a27177f4888503);
        

        marker_439c2798ebbbecde5971c0f5dcedf9cb.bindPopup(popup_4b5d25a5b14184b8fa0e055f71a3c8b4)
        ;

        
    
    
            marker_439c2798ebbbecde5971c0f5dcedf9cb.bindTooltip(
                `<div>
                     東南植物楽園（薬用・有用植物）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_a317b2cf1eb46e655dd4091357f2b7f5 = L.marker(
                [26.2125, 127.68111],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_1083d82f097555d13787191a07bab97f = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "green", "prefix": "glyphicon"}
            );
            marker_a317b2cf1eb46e655dd4091357f2b7f5.setIcon(icon_1083d82f097555d13787191a07bab97f);
        
    
        var popup_c52b54713615526663b59927001ed5ec = L.popup({"maxWidth": 360});

        
            var html_ca3e72eb43b65aaa50d67b08a7a176e9 = $(`<div id="html_ca3e72eb43b65aaa50d67b08a7a176e9" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">琉球大学 農学部附属 フィールド（薬用区画）</div>       <div><b>所在地:</b> 沖縄県西原町</div>       <div><b>最寄駅:</b> てだこ浦西→バス</div>       <div><b>公開:</b> 平日9:00–17:00 / <b>週末:</b> 土日祝休 / <b>予約:</b> 要予約</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=琉球大学 農学部附属 フィールド（薬用区画） 沖縄県西原町" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 大学系</div>     </div>     </div>`)[0];
            popup_c52b54713615526663b59927001ed5ec.setContent(html_ca3e72eb43b65aaa50d67b08a7a176e9);
        

        marker_a317b2cf1eb46e655dd4091357f2b7f5.bindPopup(popup_c52b54713615526663b59927001ed5ec)
        ;

        
    
    
            marker_a317b2cf1eb46e655dd4091357f2b7f5.bindTooltip(
                `<div>
                     琉球大学 農学部附属 フィールド（薬用区画）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_50e3620cf7629663807069871fe398e8 = L.marker(
                [35.39111, 136.72222],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_d88ea6a29be8fc684a1794fa556ca959 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_50e3620cf7629663807069871fe398e8.setIcon(icon_d88ea6a29be8fc684a1794fa556ca959);
        
    
        var popup_0b0e266aa651f1c4cf6a33ed0f7d9cf0 = L.popup({"maxWidth": 360});

        
            var html_6ce7ce071b031d0d86c159a8e03a9461 = $(`<div id="html_6ce7ce071b031d0d86c159a8e03a9461" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">飛騨・世界生活文化センター（薬草・山野草展示）</div>       <div><b>所在地:</b> 岐阜県高山市</div>       <div><b>最寄駅:</b> 高山駅 徒歩15分</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=飛騨・世界生活文化センター（薬草・山野草展示） 岐阜県高山市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_0b0e266aa651f1c4cf6a33ed0f7d9cf0.setContent(html_6ce7ce071b031d0d86c159a8e03a9461);
        

        marker_50e3620cf7629663807069871fe398e8.bindPopup(popup_0b0e266aa651f1c4cf6a33ed0f7d9cf0)
        ;

        
    
    
            marker_50e3620cf7629663807069871fe398e8.bindTooltip(
                `<div>
                     飛騨・世界生活文化センター（薬草・山野草展示）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_481cb0ae088c847c641052ca9a682723 = L.marker(
                [36.69528, 137.21139],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_caeb188d7dc95c4f099e12413448f56e = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "cadetblue", "prefix": "glyphicon"}
            );
            marker_481cb0ae088c847c641052ca9a682723.setIcon(icon_caeb188d7dc95c4f099e12413448f56e);
        
    
        var popup_4b827f1a2499de52772d41bdc65cf4e0 = L.popup({"maxWidth": 360});

        
            var html_f9b27fc35a3b0a05bf5b0d7edea21d5e = $(`<div id="html_f9b27fc35a3b0a05bf5b0d7edea21d5e" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">富山市民プラザ 屋上ガーデン（ハーブ）</div>       <div><b>所在地:</b> 富山県富山市</div>       <div><b>最寄駅:</b> グランドプラザ前 徒歩</div>       <div><b>公開:</b> 10:00–20:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=富山市民プラザ 屋上ガーデン（ハーブ） 富山県富山市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: その他</div>     </div>     </div>`)[0];
            popup_4b827f1a2499de52772d41bdc65cf4e0.setContent(html_f9b27fc35a3b0a05bf5b0d7edea21d5e);
        

        marker_481cb0ae088c847c641052ca9a682723.bindPopup(popup_4b827f1a2499de52772d41bdc65cf4e0)
        ;

        
    
    
            marker_481cb0ae088c847c641052ca9a682723.bindTooltip(
                `<div>
                     富山市民プラザ 屋上ガーデン（ハーブ）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_13953be4db7437209f3068f5fb0f0132 = L.marker(
                [36.59444, 136.62556],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_dd97c57710f2434e07eaad23d8361aa3 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_13953be4db7437209f3068f5fb0f0132.setIcon(icon_dd97c57710f2434e07eaad23d8361aa3);
        
    
        var popup_3bd6e52286a69c5da9de94a43507db21 = L.popup({"maxWidth": 360});

        
            var html_32a7ef65a0260d1a0a32fadef7b69dc2 = $(`<div id="html_32a7ef65a0260d1a0a32fadef7b69dc2" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">金沢城公園・兼六園（有用植物案内）</div>       <div><b>所在地:</b> 石川県金沢市</div>       <div><b>最寄駅:</b> 金沢駅→バス</div>       <div><b>公開:</b> 7:00–18:00（季節） / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=金沢城公園・兼六園（有用植物案内） 石川県金沢市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_3bd6e52286a69c5da9de94a43507db21.setContent(html_32a7ef65a0260d1a0a32fadef7b69dc2);
        

        marker_13953be4db7437209f3068f5fb0f0132.bindPopup(popup_3bd6e52286a69c5da9de94a43507db21)
        ;

        
    
    
            marker_13953be4db7437209f3068f5fb0f0132.bindTooltip(
                `<div>
                     金沢城公園・兼六園（有用植物案内）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_8fd869ebbb854787bd43b88fb4dab190 = L.marker(
                [35.66389, 138.56833],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_beb9551958c4f164aecd18f10b832c94 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_8fd869ebbb854787bd43b88fb4dab190.setIcon(icon_beb9551958c4f164aecd18f10b832c94);
        
    
        var popup_fbe2a0adc29bc1a6dd9b97bd086641c5 = L.popup({"maxWidth": 360});

        
            var html_fa2d289f14c89b01617062a283073f92 = $(`<div id="html_fa2d289f14c89b01617062a283073f92" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">甲府市遊亀公園（ボタニカル）</div>       <div><b>所在地:</b> 山梨県甲府市</div>       <div><b>最寄駅:</b> 甲府駅→バス</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=甲府市遊亀公園（ボタニカル） 山梨県甲府市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_fbe2a0adc29bc1a6dd9b97bd086641c5.setContent(html_fa2d289f14c89b01617062a283073f92);
        

        marker_8fd869ebbb854787bd43b88fb4dab190.bindPopup(popup_fbe2a0adc29bc1a6dd9b97bd086641c5)
        ;

        
    
    
            marker_8fd869ebbb854787bd43b88fb4dab190.bindTooltip(
                `<div>
                     甲府市遊亀公園（ボタニカル）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_15197baf737f8ce7c7420a0d0cea9f4d = L.marker(
                [35.02139, 135.75556],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_4c2565a28502e607fcead79ad0cb64b0 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_15197baf737f8ce7c7420a0d0cea9f4d.setIcon(icon_4c2565a28502e607fcead79ad0cb64b0);
        
    
        var popup_08e06f20b8e90186582c19e1086f55c5 = L.popup({"maxWidth": 360});

        
            var html_6a378d0eacadf46d939d58b1bb6d9077 = $(`<div id="html_6a378d0eacadf46d939d58b1bb6d9077" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">京都府立丹後海と星の見える丘公園（薬草の道）</div>       <div><b>所在地:</b> 京都府宮津市</div>       <div><b>最寄駅:</b> 宮津駅→バス</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=京都府立丹後海と星の見える丘公園（薬草の道） 京都府宮津市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_08e06f20b8e90186582c19e1086f55c5.setContent(html_6a378d0eacadf46d939d58b1bb6d9077);
        

        marker_15197baf737f8ce7c7420a0d0cea9f4d.bindPopup(popup_08e06f20b8e90186582c19e1086f55c5)
        ;

        
    
    
            marker_15197baf737f8ce7c7420a0d0cea9f4d.bindTooltip(
                `<div>
                     京都府立丹後海と星の見える丘公園（薬草の道）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_e4a8b6dc74bd9f6afaa19752893d4cb2 = L.marker(
                [34.68528, 135.83278],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_e8d42b74ce412e8ecef7d3061858a106 = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "cadetblue", "prefix": "glyphicon"}
            );
            marker_e4a8b6dc74bd9f6afaa19752893d4cb2.setIcon(icon_e8d42b74ce412e8ecef7d3061858a106);
        
    
        var popup_c332df6ee14fbac76e53763ad8187297 = L.popup({"maxWidth": 360});

        
            var html_b467abc3a9cacd7ddcc7bc7001cc9d96 = $(`<div id="html_b467abc3a9cacd7ddcc7bc7001cc9d96" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">奈良市 ならまち格子の家 庭（薬草の坪庭）</div>       <div><b>所在地:</b> 奈良県奈良市</div>       <div><b>最寄駅:</b> 近鉄奈良 徒歩10分</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=奈良市 ならまち格子の家 庭（薬草の坪庭） 奈良県奈良市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: その他</div>     </div>     </div>`)[0];
            popup_c332df6ee14fbac76e53763ad8187297.setContent(html_b467abc3a9cacd7ddcc7bc7001cc9d96);
        

        marker_e4a8b6dc74bd9f6afaa19752893d4cb2.bindPopup(popup_c332df6ee14fbac76e53763ad8187297)
        ;

        
    
    
            marker_e4a8b6dc74bd9f6afaa19752893d4cb2.bindTooltip(
                `<div>
                     奈良市 ならまち格子の家 庭（薬草の坪庭）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_261d62fe3223a5a6b49b0d47100dfd3c = L.marker(
                [35.00444, 135.86833],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_f485426eac134121fdd8faf597a8e9cc = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "cadetblue", "prefix": "glyphicon"}
            );
            marker_261d62fe3223a5a6b49b0d47100dfd3c.setIcon(icon_f485426eac134121fdd8faf597a8e9cc);
        
    
        var popup_369638f593d8eaccf5dac6eb61a7d22e = L.popup({"maxWidth": 360});

        
            var html_897b3889964720d11730581963081970 = $(`<div id="html_897b3889964720d11730581963081970" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">滋賀・余呉薬草の里（展示圃）</div>       <div><b>所在地:</b> 滋賀県長浜市</div>       <div><b>最寄駅:</b> 木ノ本駅→バス</div>       <div><b>公開:</b> 要確認 / <b>週末:</b> 土日祝要確認 / <b>予約:</b> 要確認</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=滋賀・余呉薬草の里（展示圃） 滋賀県長浜市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: その他</div>     </div>     </div>`)[0];
            popup_369638f593d8eaccf5dac6eb61a7d22e.setContent(html_897b3889964720d11730581963081970);
        

        marker_261d62fe3223a5a6b49b0d47100dfd3c.bindPopup(popup_369638f593d8eaccf5dac6eb61a7d22e)
        ;

        
    
    
            marker_261d62fe3223a5a6b49b0d47100dfd3c.bindTooltip(
                `<div>
                     滋賀・余呉薬草の里（展示圃）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_ac79e3fa444d529b621283b26778fa88 = L.marker(
                [34.68639, 135.52],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_729b7be901dacde923c093962e8fb28f = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_ac79e3fa444d529b621283b26778fa88.setIcon(icon_729b7be901dacde923c093962e8fb28f);
        
    
        var popup_14b31e143c3906481cd761775ae1fd73 = L.popup({"maxWidth": 360});

        
            var html_b86251185579e68c3e9febb66b4079ed = $(`<div id="html_b86251185579e68c3e9febb66b4079ed" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">大阪・長居植物園（薬用・有用植物）</div>       <div><b>所在地:</b> 大阪府大阪市</div>       <div><b>最寄駅:</b> 長居駅 徒歩6分</div>       <div><b>公開:</b> 9:30–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=大阪・長居植物園（薬用・有用植物） 大阪府大阪市" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_14b31e143c3906481cd761775ae1fd73.setContent(html_b86251185579e68c3e9febb66b4079ed);
        

        marker_ac79e3fa444d529b621283b26778fa88.bindPopup(popup_14b31e143c3906481cd761775ae1fd73)
        ;

        
    
    
            marker_ac79e3fa444d529b621283b26778fa88.bindTooltip(
                `<div>
                     大阪・長居植物園（薬用・有用植物）
                 </div>`,
                {"sticky": true}
            );
        
    
            var marker_33686680d7a3510077c696755e6d820a = L.marker(
                [34.69139, 135.18306],
                {}
            ).addTo(marker_cluster_e1b9e4cb94e5574582658daa40b9fc35);
        
    
            var icon_2b49d3348ee214c7acdb283f1f84e37c = L.AwesomeMarkers.icon(
                {"extraClasses": "fa-rotate-0", "icon": "leaf", "iconColor": "white", "markerColor": "orange", "prefix": "glyphicon"}
            );
            marker_33686680d7a3510077c696755e6d820a.setIcon(icon_2b49d3348ee214c7acdb283f1f84e37c);
        
    
        var popup_59fc25481e925c52bfe72b52c5bf1915 = L.popup({"maxWidth": 360});

        
            var html_6565f6a7ff01145a1f78cdf7b9a831c4 = $(`<div id="html_6565f6a7ff01145a1f78cdf7b9a831c4" style="width: 100.0%; height: 100.0%;">     <div style="font-family: 'Hiragino Sans','Noto Sans JP',sans-serif; font-size:13px; line-height:1.5;">       <div style="font-weight:700; color:#2e5e4e; margin-bottom:4px;">神戸市立森林植物園（薬草・有用植物）</div>       <div><b>所在地:</b> 兵庫県神戸市北区</div>       <div><b>最寄駅:</b> 北鈴蘭台→バス</div>       <div><b>公開:</b> 9:00–17:00 / <b>週末:</b> 土日祝OK / <b>予約:</b> 不要</div>       <div style="margin-top:4px;">         <a href="nan" target="_blank" rel="noopener">公式/詳細</a> |         <a href="https://www.google.com/maps/search/?api=1&query=神戸市立森林植物園（薬草・有用植物） 兵庫県神戸市北区" target="_blank" rel="noopener">Googleマップ</a>       </div>       <div style="margin-top:6px; font-size:12px; color:#6b5e4a;">種別: 公立・観光</div>     </div>     </div>`)[0];
            popup_59fc25481e925c52bfe72b52c5bf1915.setContent(html_6565f6a7ff01145a1f78cdf7b9a831c4);
        

        marker_33686680d7a3510077c696755e6d820a.bindPopup(popup_59fc25481e925c52bfe72b52c5bf1915)
        ;

        
    
    
            marker_33686680d7a3510077c696755e6d820a.bindTooltip(
                `<div>
                     神戸市立森林植物園（薬草・有用植物）
                 </div>`,
                {"sticky": true}
            );
        
</script>
</html>