# FoxAssistant — هوش مصنوعی آفلاین با دات‌نت

کد سری ۱۱ قسمتی کانال [CSharpFox](https://www.youtube.com/@CSharpFox).
ساخت یک دستیار محلی با C#، .NET 10 و Ollama؛ از چت ساده تا حافظه، جست‌وجوی معنایی، RAG، MCP و Agent.

## قسمت‌ها

| قسمت | موضوع | کد |
|---|---|---|
| 1 | اولین چت با Ollama و IChatClient | [episode-01](foxassistant-episode-01.zip) |
| 2 | حافظه و System Prompt | [episode-02](foxassistant-episode-02.zip) |
| 3 | Web API و پاسخ زنده SSE | [episode-03](foxassistant-episode-03.zip) |
| 4 | Pipeline، کش و تله‌متری | [episode-04](foxassistant-episode-04.zip) |
| 5 | خروجی ساخت‌یافته | [episode-05](foxassistant-episode-05.zip) |
| 6 | Tool Calling و تأیید کاربر | [episode-06](foxassistant-episode-06.zip) |
| 7 | Embedding و جست‌وجوی ترکیبی — نسخه نهایی جدید | [episode-07](foxassistant-episode-07.zip) |
| 8 | RAG روی اسناد سازمان | [episode-08](foxassistant-episode-08.zip) |
| 9 | MCP Server و کلاینت | [episode-09](foxassistant-episode-09.zip) |
| 10 | Agent و اجرای مرحله‌ای | [episode-10](foxassistant-episode-10.zip) |
| 11 | خطای ابزار، تلاش مجدد و پایان سری | [episode-11](foxassistant-episode-11.zip) |

هر فایل ZIP یک نسخه مستقل از همان قسمت را با ساختار پوشه‌ها نگه می‌دارد. ZIP قسمت موردنظر را دانلود و استخراج کنید. داخل فایل، پوشه episode-NN قرار دارد. قسمت ۷ از پوشه نهایی `FoxAssistant-07-Embeddings-v2` گرفته شده است. فایل‌های ویدئو، خروجی ساخت و پایگاه‌داده محلی در این مخزن قرار ندارند. زیرنویس و فصل‌بندی هر قسمت در پوشه `video-info` همان قسمت است.

## اجرای نسخه پایانی

پیش‌نیازها: .NET 10 SDK و Ollama. دانلود اولیه ابزارها، بسته‌ها و مدل‌ها به اینترنت نیاز دارد؛ استنتاج مدل پس از آماده‌سازی محلی انجام می‌شود.

```powershell
ollama pull qwen3:4b-instruct-2507-q4_K_M
ollama pull bge-m3
cd episode-11
dotnet restore
dotnet run
```

سپس آدرس اعلام‌شده در ترمینال را باز کنید (تنظیم دمو: `http://localhost:5000`). برای قسمت اول مدل `gemma3:4b` استفاده شده است؛ مدل و تنظیمات هر قسمت را در کد یا `appsettings.json` همان پوشه ببینید.

نسخه پایانی یک کلاینت جدا در `episode-11/client` هم دارد. راهنمای اصلی قسمت پایانی در README داخل ZIP قسمت ۱۱ است.

## محدوده آموزشی

کلیدهای دارای پیشوند `dev-` و هدر `X-User` نمونه دمو هستند. احراز هویت و مجوزدهی این دمو جایگزین طراحی امنیتی محیط عملیاتی نیست. داده‌های samples و docs، نمونه‌های آموزشی پروژه‌اند. برای داده واقعی سازمان باید دسترسی و نگهداری داده‌ها جداگانه بررسی شود.

مدل کوچک ممکن است اشتباه کند و اجرا روی CPU کند باشد. نتایج مقایسه مدل‌ها و Agent، نتایج همان سناریوهای آموزشی‌اند و تضمین عمومی دقت نیستند.
