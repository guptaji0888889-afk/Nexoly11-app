# Nexoly11 DeepAR Effects — जरूरी सेटअप

## इस ZIP में अभी क्या काम करता है
- DeepAR Web SDK और Aviators sample lens CDN से लोड होता है।
- बाकी effect tiles केवल catalogue entries हैं; उनके असली `.deepar` files इस ZIP में मौजूद नहीं हैं।
- अब missing files वाले effects disabled रहेंगे और गलत asset path पर click करने से error नहीं आएगा।

## असली AR effects जोड़ने का तरीका
1. DeepAR Developer Portal में अपने Web App के लिए license और domain allow-list जांचें।
2. DeepAR की official Free Effects Pack / Asset Store से वे effect files डाउनलोड करें जिनका उपयोग करने का अधिकार आपके पास है।
3. Original `.deepar` files को इसी folder में रखें: `assets/deepar/`.
4. `deep-ar-camera.html` में हर effect के `asset` path और वास्तविक filename का exact match करें। Filename का uppercase/lowercase भी समान होना चाहिए।
5. पूरी `Nexoly11-app-main` directory GitHub repository में upload करें; केवल HTML file upload न करें।
6. GitHub Pages deploy होने के बाद browser cache साफ करके test करें।

## ध्यान दें
- Effect का नाम, emoji या button बनाने से असली lens नहीं बनता। हर AR lens के लिए DeepAR-compatible original asset जरूरी है।
- Face tracking callback तभी fire होता है जब loaded lens face tracking इस्तेमाल करता है।
- GitHub Pages पर `.deepar` assets repository में मौजूद और public fetch के लिए उपलब्ध होने चाहिए।
- DeepAR license key को Developer Portal में अपने deployed domain तक restrict रखें।

Official docs: https://docs.deepar.ai/deepar-sdk/platforms/web/getting-started/
Official effects guide: https://docs.deepar.ai/deepar-sdk/filters/
