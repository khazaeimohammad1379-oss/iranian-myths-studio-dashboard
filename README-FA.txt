داشبورد حرفه‌ای IRANIAN MYTHS STUDIO
محتویات:
- index.html: داشبورد واکنش‌گرا
- render.yaml: تنظیم انتشار Static Site در Render

راه‌اندازی:
1) فایل‌های داخل ZIP را در ریشه مخزن مستقل iranian-myths-studio-dashboard قرار دهید.
2) در Render، Static Site را به همین مخزن و شاخه main متصل کنید؛ Publish Directory برابر . و Build Command خالی باشد.
3) در Google Cloud، برای OAuth Web Client دامنه نهایی Render را در Authorized JavaScript origins ثبت کنید.
4) YouTube Data API v3 و YouTube Analytics API را فعال کنید.
5) اگر Consent Screen روی Testing است، حساب مالک کانال را در Test users اضافه کنید.

مهم:
- Client ID فعلی در فایل index.html همان شناسه عمومی ارائه‌شده در گفتگو است.
- هیچ Client Secret یا رمز عبوری در فایل قرار نگرفته است.
- 36 قابلیت در این نسخه فعال هستند یا با داده‌های خواندنی/محلی کار می‌کنند.
- 4 قابلیت نوشتنی (پاسخ/حذف دیدگاه، آپلود/زمان‌بندی و ویرایش متادیتا) عمداً فعال نشده‌اند؛ برای اجرای واقعی به OAuth scopes مناسب، بک‌اند امن و بررسی مجوزهای گوگل نیاز است.
- درآمد محاسبه‌شده صرفاً برآورد فرضی است، نه درآمد واقعی.
- برای استفاده عمومی و پایدار، باید دامنه OAuth، سهمیه API و دسترسی حساب آزمایش شوند.
