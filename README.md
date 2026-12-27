<p align="center">
  <img src="logo.png" alt="STORM IMAGES" width="128" height="128"/>
</p>

<h1 align="center">STORM IMAGES</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%A1%D1%82%D0%B5%D0%BA-C%23_.NET_%2B_WPF_Fluent-8b5cf6?style=for-the-badge&logo=dotnet&logoColor=white" alt="Стек C# .NET + WPF Fluent"/>
  <img src="https://img.shields.io/badge/%D0%A1%D0%B5%D1%80%D0%B2%D0%B5%D1%80-Python_%2B_FastAPI_%2B_PyTorch-06b6d4?style=for-the-badge&logo=python&logoColor=white" alt="Сервер Python + FastAPI + PyTorch"/>
  <img src="https://img.shields.io/badge/%D0%9C%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C-Qwen--Image--Edit_%2B_LoRA-a855f7?style=for-the-badge" alt="Модель Qwen-Image-Edit + LoRA"/>
  <img src="https://img.shields.io/badge/GPU-NVIDIA_CUDA-10b981?style=for-the-badge" alt="GPU NVIDIA CUDA"/>
  <img src="https://img.shields.io/badge/%D0%9F%D1%83%D0%B1%D0%BB%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F-Telegram_Bot_API-ec4899?style=for-the-badge" alt="Публикация Telegram Bot API"/>
  <img src="https://img.shields.io/badge/%D0%9E%D0%A1-Windows_10_%2F_11_x64-3b82f6?style=for-the-badge" alt="ОС Windows 10 / 11 x64"/>
</p>

## Описание

**STORM IMAGES** - программный комплекс для генерации и интеллектуального редактирования изображений на базе нейросети Qwen-Image-Edit с поддержкой специализированного LoRA-адаптера Scottzilla NSFW LoRA. Десктопное приложение на C# (.NET WPF / WinUI Fluent UI) сочетает интерфейс с эффектами Windows 11 Acrylic и Mica, динамический холст сравнения изменений, автоматическое сохранение результатов и метаданных JSON, встроенную галерею истории и прямую публикацию готовых изображений в каналы и группы Telegram через локальный асинхронный сервер FastAPI и PyTorch.

## Происхождение и форки

В основе комплекса лежит нейросетевое ядро редактирования изображений **Qwen-Image-Edit** от команды **Qwen (Alibaba Cloud)**, дополненное специализированным адаптером **Scottzilla NSFW LoRA** (`ScottzillaSystems/qwen-image-edit-plus-nsfw-lora`). Серверная часть построена как асинхронный микросервис на **FastAPI**, **Hugging Face Diffusers**, **PyTorch** и **Telegram Bot API**, а десктопный клиент выполнен на **WPF / WinUI Fluent UI** (.NET) с архитектурой **CommunityToolkit.Mvvm**.

## Описание технологического стека

- **Языки и рантаймы**: C# (.NET), Python, PowerShell, Batch.
- **Пользовательский интерфейс**: XAML, WPF / WinUI Fluent Design с эффектами Windows 11 Acrylic и Mica, CommunityToolkit.Mvvm, система из 8 тем экосистемы STORM SOFT.
- **Нейросетевой стек**: PyTorch (CUDA), Hugging Face Diffusers, SafeTensors, Transformers, Accelerate, Pillow.
- **Серверный и сетевой стек**: FastAPI, Uvicorn, HTTPX, Telegram Bot API.
- **Сборка и защита**: Single-File Executable с цифровой подписью Authenticode SHA-256 (STORM TEAM).

## Ключевые возможности

- **Интеллектуальное редактирование изображений**: загрузка исходного кадра через Drag & Drop, настройка позитивного и негативного промптов, точная калибровка силы LoRA (0.0-1.5), количества шагов инференса (10-60) и соответствия промпту (CFG Guidance Scale).
- **Динамический холст и автосохранение**: интерактивное сравнение исходного и обработанного изображений с мгновенным сохранением результатов и сопутствующих JSON-метаданных в выбранную папку.
- **Интеграция с Telegram-каналами и группами**: прямая отправка сгенерированных изображений в публичные и приватные чаты через Telegram Bot API с настраиваемыми шаблонами подписей (промпт, сид, параметры LoRA).
- **Галерея и история генераций**: встроенный каталог созданных работ с быстрым предпросмотром, копированием в буфер обмена, удалением и повторной публикацией в Telegram.
- **Мультитематический интерфейс**: 8 тем оформления экосистемы STORM SOFT (STORM MIDNIGHT по умолчанию, STORM DARK, STORM NIGHT, STORM DAY, STORM MATRIX, STORM CYBERPUNK, STORM FANTASY, STORM WARHAMMER 40K) с эффектами Acrylic и Mica.
- **Управление локальным сервером инференса**: автоматический запуск и мониторинг состояния сервера из бокового меню, проверка доступности NVIDIA CUDA и объема видеопамяти (VRAM).

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 10 (20H2-22H2) и Windows 11 (21H2-24H2) x64.
- **Аппаратные требования**: видеокарта NVIDIA с поддержкой CUDA (рекомендуется от 8 ГБ VRAM) для ускорения инференса либо режим CPU для ознакомительного запуска.

## Установка и запуск

- **Загрузка релиза**: скачайте инсталлятор `Setup.exe` или портативный архив `Portable.zip` из раздела **Releases** на GitHub.
- **Установка и подготовка**: запустите `Setup.exe` и следуйте подсказкам мастера или распакуйте `Portable.zip` в удобную папку.
- **Настройка параметров**: укажите директорию для автосохранения изображений и JSON-метаданных, а при необходимости введите токен Telegram-бота и ID целевого канала или группы.
- **Запуск локального AI-сервера**: запустите сервер инференса встроенной кнопкой в боковом меню приложения или скриптом `run_server.bat` в папке `StormImagesServer`.
- **Генерация и редактирование**: перетащите исходное изображение на холст, введите промпт, настройте параметры LoRA и нажмите **Сгенерировать изображение**.

## Благодарности

- **Модели и нейросетевой стек**: Qwen (Alibaba Cloud) за фундаментальную модель Qwen-Image-Edit, ScottzillaSystems за адаптер qwen-image-edit-plus-nsfw-lora, команды Hugging Face (Diffusers, Transformers, Accelerate, SafeTensors) и PyTorch за движок инференса и вычисления CUDA.
- **Серверные технологии и библиотеки**: FastAPI (Sebastián Ramírez / tiangolo), Uvicorn, HTTPX, Pillow и открытый интерфейс Telegram Bot API.
- **Десктопная платформа и UI**: Microsoft .NET, WPF / WinUI Fluent Design и библиотека CommunityToolkit.Mvvm.
- **Дизайн-система и экосистема**: единая палитра тем оформления экосистемы STORM SOFT (STORM MIDNIGHT, STORM DARK, STORM NIGHT, STORM DAY, STORM MATRIX, STORM CYBERPUNK, STORM FANTASY, STORM WARHAMMER 40K) и сборка с цифровой подписью Authenticode SHA-256.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**KI-Suite zur Bildgenerierung und -bearbeitung auf Basis von Qwen-Image-Edit und LoRA mit Windows 11 Fluent UI, Vergleichsleinwand und direktem Telegram-Publishing.**

- Intelligente Bildbearbeitung per Drag & Drop mit praeziser Steuerung von LoRA-Staerke (0.0-1.5), Inferenzschritten (10-60) und CFG Guidance Scale.
- Dynamische Vergleichsleinwand sowie automatische Speicherung generierter Bilder samt JSON-Metadaten im gewaehlten Zielordner.
- Direkte Veroeffentlichung in oeffentlichen und privaten Telegram-Kanaelen und Gruppen ueber die Bot API mit anpassbaren Beschreibungs-Vorlagen.
- Integrierte Galerie und Verlaufshistorie mit Schnellvorschau, Zwischenablage-Kopie, Loeschfunktion und erneutem Telegram-Versand.
- Automatischer Start und Statusueberwachung des lokalen FastAPI- und PyTorch-Servers inklusive CUDA- und VRAM-Pruefung sowie 8 UI-Themes.

Laden Sie Setup.exe oder Portable.zip aus den GitHub Releases herunter, konfigurieren Sie Speicherordner und Telegram-Daten und starten Sie den lokalen Server ueber das Seitenmenue oder run_server.bat.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**AI image generation and editing suite powered by Qwen-Image-Edit and LoRA with a Windows 11 Fluent UI, comparison canvas, and automated Telegram publishing.**

- Intelligent Drag & Drop image editing with positive/negative prompts and fine control over LoRA strength (0.0-1.5), inference steps (10-60), and CFG Guidance Scale.
- Dynamic before/after comparison canvas paired with instant auto-saving of outputs and JSON metadata to a selected directory.
- Direct publishing to public and private Telegram channels and groups via Telegram Bot API with customizable caption templates.
- Built-in history gallery with quick preview, clipboard copy, deletion, and one-click re-sending to Telegram.
- Automated local FastAPI and PyTorch server lifecycle with CUDA and VRAM checks plus 8 switchable Windows 11 Fluent UI themes.

Download Setup.exe or Portable.zip from GitHub Releases, configure your output folder and optional Telegram credentials, then launch the local AI server from the sidebar or run_server.bat.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Suite de generacion y edicion de imagenes con IA basada en Qwen-Image-Edit y LoRA, interfaz Windows 11 Fluent, lienzo comparativo y publicacion directa en Telegram.**

- Edicion inteligente de imagenes mediante Drag & Drop con control preciso de fuerza LoRA (0.0-1.5), pasos de inferencia (10-60) y escala CFG.
- Lienzo dinamico de comparacion visual y guardado automatico de imagenes junto con sus metadatos JSON en la carpeta elegida.
- Publicacion directa en canales y grupos de Telegram mediante Bot API con plantillas configurables de descripcion, semilla y LoRA.
- Galeria e historial integrados con vista previa rapida, copia al portapapeles, eliminacion y reenvio a Telegram.
- Inicio y supervision automatica del servidor local FastAPI y PyTorch con comprobacion de CUDA y VRAM mas 8 temas Fluent UI.

Descarga Setup.exe o Portable.zip desde GitHub Releases, configura la carpeta de guardado y tu bot de Telegram e inicia el servidor local desde el menu lateral o run_server.bat.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Suite de generation et d'edition d'images IA basee sur Qwen-Image-Edit et LoRA avec interface Windows 11 Fluent, canevas comparatif et publication Telegram.**

- Edition d'images intelligente par glisser-deposer avec reglage fin de la force LoRA (0.0-1.5), des etapes d'inference (10-60) et de l'echelle CFG.
- Canevas dynamique de comparaison avant/apres et sauvegarde automatique des images avec leurs metadonnees JSON dans le dossier choisi.
- Publication directe vers des chaines et groupes Telegram via Bot API avec modeles de legende personnalisables (prompt, seed, LoRA).
- Galerie et historique integres offrant apercu rapide, copie dans le presse-papiers, suppression et renvoi vers Telegram.
- Demarrage et suivi automatises du serveur local FastAPI et PyTorch avec verification CUDA et VRAM, accompagnes de 8 themes Fluent UI.

Telechargez Setup.exe ou Portable.zip depuis GitHub Releases, definissez le dossier de sortie et vos identifiants Telegram, puis lancez le serveur local via le menu lateral ou run_server.bat.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Suite di generazione ed editing di immagini IA basata su Qwen-Image-Edit e LoRA con interfaccia Windows 11 Fluent, confronto visivo e pubblicazione su Telegram.**

- Modifica intelligente delle immagini tramite Drag & Drop con controllo preciso di intensita LoRA (0.0-1.5), passi di inferenza (10-60) e scala CFG.
- Area di confronto dinamica tra originale e risultato con salvataggio automatico delle immagini e dei metadati JSON nella cartella scelta.
- Pubblicazione diretta su canali e gruppi Telegram tramite Bot API con modelli personalizzabili per prompt, seed e parametri LoRA.
- Galleria e cronologia integrate con anteprima rapida, copia negli appunti, eliminazione e reinvio immediato su Telegram.
- Avvio e monitoraggio automatico del server locale FastAPI e PyTorch con verifica CUDA e VRAM e 8 temi Windows 11 Fluent UI.

Scarica Setup.exe o Portable.zip da GitHub Releases, imposta la cartella di salvataggio e i dati del bot Telegram, quindi avvia il server locale dal menu laterale o da run_server.bat.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Suite de geracao e edicao de imagens com IA baseada em Qwen-Image-Edit e LoRA, com interface Windows 11 Fluent, comparacao visual e envio automatico ao Telegram.**

- Edicao inteligente de imagens via Drag & Drop com ajuste fino de forca LoRA (0.0-1.5), passos de inferencia (10-60) e escala CFG.
- Tela dinamica de comparacao visual com salvamento automatico das imagens geradas e metadados em JSON na pasta selecionada.
- Publicacao direta em canais e grupos do Telegram via Bot API com modelos personalizaveis de legenda para prompt, seed e LoRA.
- Galeria e historico integrados com visualizacao rapida, copia para a area de transferencia, exclusao e reenvio ao Telegram.
- Inicializacao e monitoramento do servidor local FastAPI e PyTorch com verificacao de CUDA e VRAM alem de 8 temas Fluent UI.

Baixe Setup.exe ou Portable.zip em GitHub Releases, configure a pasta de saida e o bot do Telegram e inicie o servidor local pelo menu lateral ou por run_server.bat.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Bo cong cu tao va chinh sua anh AI dua tren Qwen-Image-Edit va LoRA voi giao dien Windows 11 Fluent, khung so sanh va tu dong dang Telegram.**

- Chinh sua anh thong minh qua Drag & Drop voi tuy chinh luc LoRA (0.0-1.5), so buoc suy luan (10-60) va CFG Guidance Scale.
- Khung ve so sanh truoc va sau truc quan kem tu dong luu anh va tep metadata JSON vao thu muc da chon.
- Dang anh truc tiep len kenh va nhom Telegram qua Bot API voi mau chu thich tuy chinh gom prompt, seed va thong so LoRA.
- Thu vien va lich su tich hop ho tro xem nhanh, sao chep vao khay nho tam, xoa va gui lai len Telegram.
- Quan ly may chu FastAPI va PyTorch cuc bo co kiem tra NVIDIA CUDA, VRAM cung 8 giao dien Windows 11 Fluent UI.

Tai Setup.exe hoac Portable.zip tu GitHub Releases, chon thu muc luu va thong tin Telegram roi khoi chay may chu AI tu thanh ben hoac run_server.bat.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Праграмны комплекс для генерацыі і рэдагавання выяў на базе Qwen-Image-Edit і LoRA з інтэрфейсам Windows 11 Fluent, параўнаннем на палатне і аўтапостынгам у Telegram.**

- Інтэлектуальнае рэдагаванне выяў праз Drag & Drop з дакладнай наладай сілы LoRA (0.0-1.5), колькасці крокаў інферэнсу (10-60) і CFG Guidance Scale.
- Дынамічнае палатно параўнання зменаў і аўтаматычнае захаванне гатовых выяў разам з метаданымі JSON у абраную папку.
- Прамая публікацыя ў публічныя і прыватныя каналы і групы Telegram праз Bot API з наладжвальнымі шаблонамі подпісаў.
- Убудаваная галерэя гісторыі генерацый з хуткім праглядам, капіраваннем у буфер абмену, выдаленнем і паўторнай адпраўкай.
- Аўтаматычны запуск і маніторынг лакальнага сервера FastAPI і PyTorch з праверкай NVIDIA CUDA, VRAM і падтрымкай 8 тэм афармлення.

Спампуйце Setup.exe або Portable.zip з GitHub Releases, пакажыце папку захавання і даныя Telegram-бота, пасля чаго запусціце сервер інферэнсу з бакавога меню або праз run_server.bat.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Программный комплекс генерации и редактирования изображений на базе Qwen-Image-Edit и LoRA с интерфейсом Windows 11 Fluent, холстом сравнения и автопостингом в Telegram.**

- Интеллектуальное редактирование через Drag & Drop с настройкой силы LoRA (0.0-1.5), числа шагов (10-60) и параметра CFG Guidance Scale.
- Динамический холст сравнения изменений и автоматическое сохранение изображений вместе с JSON-метаданными в выбранную папку.
- Прямая публикация в каналы и группы Telegram через Bot API с настраиваемыми шаблонами описаний (промпт, сид, параметры LoRA).
- Встроенная галерея и история генераций с быстрым предпросмотром, копированием в буфер обмена, удалением и повторной отправкой.
- Управление локальным сервером FastAPI и PyTorch с проверкой NVIDIA CUDA и VRAM, а также 8 тем оформления Windows 11 Fluent UI.

Скачайте Setup.exe или Portable.zip из GitHub Releases, укажите папку сохранения и данные Telegram-бота, затем запустите локальный сервер из бокового меню или через run_server.bat.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Програмний комплекс генерації та редагування зображень на базі Qwen-Image-Edit і LoRA з інтерфейсом Windows 11 Fluent, полотном порівняння та автопостингом у Telegram.**

- Інтелектуальне редагування зображень через Drag & Drop із точним налаштуванням сили LoRA (0.0-1.5), кроків інференсу (10-60) і CFG Guidance Scale.
- Динамічне полотно порівняння змін та автоматичне збереження згенерованих зображень і JSON-метаданих у вибрану папку.
- Пряма публікація в публічні й приватні канали та групи Telegram через Bot API із шаблонами підписів для промпта, сіду й LoRA.
- Вбудована галерея історії генерацій зі швидким переглядом, копіюванням у буфер обміну, видаленням і повторним надсиланням.
- Автозапуск і моніторинг локального сервера FastAPI та PyTorch із перевіркою NVIDIA CUDA, VRAM і підтримкою 8 тем оформлення.

Завантажте Setup.exe або Portable.zip із GitHub Releases, вкажіть папку збереження та дані Telegram-бота, а потім запустіть сервер з бічного меню або через run_server.bat.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**Qwen-Image-Edit اور LoRA پر مبنی AI تصویر سازی اور ایڈیٹنگ سوٹ، جس میں Windows 11 Fluent UI، موازنہ کینوس اور خودکار Telegram پبلشنگ شامل ہے۔**

- ڈریگ اینڈ ڈراپ امیج ایڈیٹنگ، پازیٹو اور نیگیٹو پرامپٹس، LoRA طاقت (0.0-1.5)، انفرینس اسٹیپس (10-60) اور CFG اسکیل کا درست کنٹرول۔
- تبدیلیوں کے موازنے کے لیے متحرک کینوس اور منتخب فولڈر میں JSON میٹاڈیٹا کے ساتھ تصاویر کی خودکار محفوظ کاری۔
- پرامپٹ، سیڈ اور LoRA پیرامیٹرز پر مبنی حسبِ منشا کیپشن ٹیمپلیٹس کے ساتھ Telegram چینلز اور گروپس میں براہِ راست اشاعت۔
- فوری پیش نظارہ، کلپ بورڈ کاپی، حذف اور Telegram پر دوبارہ بھیجنے کی سہولت کے ساتھ بلٹ ان گیلری اور ہسٹری۔
- CUDA اور VRAM کی جانچ کے ساتھ مقامی FastAPI اور PyTorch سرور کا انتظام اور 8 تھیمز والا Windows 11 Fluent انٹرفیس۔

GitHub Releases سے Setup.exe یا Portable.zip ڈاؤن لوڈ کریں، آؤٹ پٹ فولڈر اور Telegram سیٹنگز درج کریں، اور سائیڈ بار یا run_server.bat سے مقامی AI سرور چلائیں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**مجموعة متكاملة لتوليد وتحرير الصور بالذكاء الاصطناعي تعتمد على Qwen-Image-Edit وLoRA مع واجهة Windows 11 Fluent وإدارة خادم محلي ونشر تلقائي على Telegram.**

- تحرير وتوليد ذكي للصور عبر السحب والإفلات مع ضبط دقيق لقوة LoRA (0.0-1.5) وخطوات الاستدلال (10-60) ومعامل CFG.
- لوحة مقارنة تفاعلية بين الصورة الأصلية والمعدلة مع حفظ تلقائي للصور وبيانات JSON الوصفية في مجلد مخصص.
- نشر مباشر إلى قنوات ومجموعات Telegram عبر Bot API مع قوالب وصف قابلة للتخصيص تشمل النص والبذرة وإعدادات LoRA.
- معرض وسجل مدمج للأعمال المولدة مع معاينة سريعة ونسخ للحافظة وإعادة إرسال إلى Telegram.
- تشغيل ومراقبة خادم الذكاء الاصطناعي المحلي على FastAPI وPyTorch مع التحقق من CUDA وحجم VRAM ودعم ثماني سمات واجهة.

حمّل ملف Setup.exe أو الأرشيف المحمول Portable.zip من Releases على GitHub، وحدد مجلد الحفظ وبيانات Telegram، ثم شغّل خادم الذكاء الاصطناعي من القائمة الجانبية أو عبر run_server.bat.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**Qwen-Image-Edit और LoRA आधारित AI इमेज जनरेशन व एडिटिंग सूट, जिसमें Windows 11 Fluent UI, तुलना कैनवास और ऑटोमेटिक Telegram पब्लिशिंग शामिल है।**

- ड्रैग और ड्रॉप के साथ इमेज एडिटिंग, पॉजिटिव/नेगेटिव प्रॉम्प्ट, LoRA स्ट्रेंथ (0.0-1.5), इन्फरेंस स्टेप्स (10-60) और CFG स्केल का सटीक नियंत्रण।
- बदलावों की तुलना के लिए डायनामिक कैनवास और चुने गए फोल्डर में JSON मेटाडेटा के साथ छवियों की ऑटो-सेविंग।
- प्रॉम्प्ट, सीड और LoRA पैरामीटर वाले कस्टम कैप्शन टेम्पलेट्स के साथ Telegram चैनलों और ग्रुपों में सीधी पोस्टिंग।
- तेज प्रीव्यू, क्लिपबोर्ड कॉपी, डिलीट और Telegram पर दोबारा भेजने की सुविधा के साथ बिल्ट-इन गैलरी और इतिहास।
- CUDA व VRAM जांच के साथ FastAPI और PyTorch लोकल सर्वर नियंत्रण तथा 8 थीम वाला Windows 11 Fluent इंटरफेस।

GitHub Releases से Setup.exe या Portable.zip डाउनलोड करें, सेव फोल्डर और Telegram विवरण सेट करें, फिर साइडबार या run_server.bat से लोकल सर्वर चलाएं।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**Windows 11 Fluent ইন্টারফেস, তুলনামূলক ক্যানভাস এবং Telegram অটো-পাবলিশিংসহ Qwen-Image-Edit ও LoRA ভিত্তিক AI ছবি তৈরি ও সম্পাদনার পূর্ণাঙ্গ সিস্টেম।**

- ড্র্যাগ-অ্যান্ড-ড্রপ ছবি আপলোড, পজিটিভ/নেগেটিভ প্রম্পট, LoRA শক্তি (0.0-1.5), ইনফারেন্স ধাপ (10-60) এবং CFG স্কেলের সূক্ষ্ম নিয়ন্ত্রণ।
- মূল ও সম্পাদিত ছবির তুলনার জন্য ডাইনামিক ক্যানভাস এবং নির্বাচিত ফোল্ডারে JSON মেটাডেটাসহ স্বয়ংক্রিয় সংরক্ষণ।
- কাস্টম ক্যাপশন টেমপ্লেটসহ (প্রম্পট, সিড, LoRA মান) সরাসরি Telegram চ্যানেল ও গ্রুপে অটো-পোস্টিং।
- দ্রুত প্রিভিউ, ক্লিপবোর্ড কপি, মুছে ফেলা এবং পুনরায় Telegram-এ পাঠানোর সুবিধাসহ বিল্ট-ইন গ্যালারি ও ইতিহাস।
- CUDA ও VRAM যাচাইসহ FastAPI/PyTorch লোকাল সার্ভার পরিচালনা এবং ৮টি থিমযুক্ত Windows 11 Fluent ইন্টারফেস।

GitHub Releases থেকে Setup.exe অথবা Portable.zip ডাউনলোড করে সেভ ফোল্ডার ও Telegram সেটিংস দিন এবং সাইডবার বা run_server.bat দিয়ে লোকাল সার্ভার চালু করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**Qwen-Image-EditとLoRAを活用し、Windows 11 Fluent UI、比較キャンバス、Telegram自動投稿を備えたAI画像生成・編集スイート。**

- ドラッグ&ドロップでの画像編集に対応し、LoRA強度(0.0-1.5)、推論ステップ数(10-60)、CFGスケールを細かく調整可能。
- 編集前後の変化を確認できる動的比較キャンバスと、指定フォルダへの画像およびJSONメタデータの自動保存を搭載。
- Telegram Bot APIにより公開・非公開チャンネルやグループへ直接投稿でき、プロンプトやシード値を含む説明テンプレートも設定可能。
- クイックプレビュー、クリップボードコピー、削除、Telegramへの再送信に対応した生成履歴ギャラリーを内蔵。
- CUDAとVRAMを自動確認するローカルFastAPI/PyTorchサーバー管理機能と、8種類のWindows 11 Fluent UIテーマを実装。

GitHub ReleasesからSetup.exeまたはPortable.zipを入手し、保存先フォルダとTelegram設定を行った後、サイドバーのボタンまたはrun_server.batでローカルサーバーを起動します。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**基于 Qwen-Image-Edit 与 LoRA 的 AI 图像生成与编辑套件，融合 Windows 11 Fluent 界面、对比画布与 Telegram 自动发布功能。**

- 支持拖放上传与智能图像编辑，可精细调节 LoRA 强度 (0.0-1.5)、推理步数 (10-60) 与 CFG 引导尺度。
- 提供动态前后对比画布，并将生成图像与 JSON 元数据自动保存至指定输出目录。
- 通过 Telegram Bot API 直接发布至公开或私密频道及群组，支持自定义提示词、种子与 LoRA 参数模板。
- 内置生成历史图库，支持快速预览、复制到剪贴板、删除以及一键重新发送至 Telegram。
- 集成 FastAPI 与 PyTorch 本地推理服务器管理，自动检测 NVIDIA CUDA 与显存容量，并提供 8 套 Fluent UI 主题。

从 GitHub Releases 下载 Setup.exe 或 Portable.zip，配置保存目录与 Telegram 机器人参数后，通过侧边栏按钮或 run_server.bat 启动本地推理服务。

</div>

</details>
