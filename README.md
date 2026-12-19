# trading

## دستیار ترند لاین و باکس (TradingView)

فایل: [`tradingview/trendline_box_assistant.pine`](tradingview/trendline_box_assistant.pine) — Pine Script نسخه‌ی ۶

استراتژی: ترند لاین ۳ برخوردی، شکست خط، شکست باکس و پولبک؛ و برگشت از باکس با پین‌بار + شکست FVG.
روند کلی از تایم‌فریم روزانه (یا ۴ ساعته) خوانده می‌شود و همه‌ی محاسبات روی کندل بسته‌شده است (ریپینت ندارد).

### استفاده در TradingView

1. Pine Editor را باز کنید.
2. محتوای فایل را جایگزین کد پیش‌فرض کنید.
3. Save و سپس Add to chart.
4. برای هشدار: Create Alert ← شرط «دستیار ترند لاین و باکس» ← `Any alert() function call`
   (یا یکی از شرط‌های «سیگنال ورود» / «هشدار مرحله»).
