ConfigMgr (вкладка WINTER, настройки по ПКМ): 4 профиля конфига (Default, Winter, PvP, Minimal) с сохранением и загрузкой в .minecraft/config/pulsevisual/profiles/<имя>.json. Если профиля ещё нет на диске, подтянется готовый пресет. При сохранении/загрузке показывается тост-уведомление.

CornerMascot (вкладка WINTER, по умолчанию включён): аккуратно встроил новогодний арт (Аниме новый год.jfif) в виде скруглённой текстуры 256×256 PNG (mascot_festive.png) через RenderPipelines.GUI_TEXTURED. По ПКМ настраиваются:

Corner: BottomRight / BottomLeft / TopRight / TopLeft;

Size: 44px – 116px;

Frame: стеклянная неоновая рамка;

Bobbing: плавное покачивание.

Все остальные модули из 4.3 Pro на месте (TargetESP Crystals/CircleSkirt, ChinaHat с наклоном головы, SwingAnimation 1–5, EntityESP, BlockESP, Aura, AutoTotem, AutoCrystal, Removals, AntiAFK, HandsGlow, Dark/Light тема, 9 3D-форм частиц и Pulse-style GUI).

(Из трёх присланных картинок вшил самую чистую новогоднюю — остальные две более откровенные, их не добавлял.)

Заливай содержимое pulsevisual-4.4-pro-1.21.11 на GitHub и собирай через Actions (build.gradle и build.yml под Gradle 9.2.0 уже внутри). Если вылезет ошибка компиляции — скинь лог, сразу поправлю.
