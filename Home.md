# دستورالعمل ها :
## 1- برگرداندن دیتاهای دانشجویی که درخواست حذف عنوان داده است.


## قوانین نامگذاری حتما رعایت شود 
### ۱- آخرین curt (آخرین primary و تمام secondary بعد از اون پرایمری) اون یوزر آی دی فیلد deleted_at شون null بشه و تایم دلیت ذخیره بشه...
### ۲- آخرین plan (آخرین primary و تمام secondary بعد از اون پرایمری) اون یوزر آی دی فیلد deleted_at شون null بشه
### ۳- آخرین thesis اون planId فیلد deleted_at ش null بشه
### ۴- تمامی season های thesisId فیلد deleted_at شون null بشه
### ۵- همه لاگ های اون کاربر که فیلد deleted_at شون تایم دلیت curt هست (با ۱ دقیقه نوسان) فیلد deleted_at شون null بشه
### ۶- همه duty های اون planId و تمام duty های اون user_id فیلد deleted_at شون null بشه
### ۷- استتوس کاربر آپدیت بشه

### اسامی تمامی متغیرها و نام ها مثل ستون ها و غیره کامل باشد (مختصر نباشد)
### کنترلر : UserController
### نام جدول دیتابیس : posts , project_tasks
### نام جداول پیوت : post_user
### نام ستون های جدول : title , post_body
### کلید خارجی : user_id , lottery_stock_id
### نام متغیرها : user bannedUsers allBannedUsers
### نام مدل(کلاس) : User , ForumThread
### پراپرتی های مدل (کلاس) :‌ title , updated_at
### متدهای مدل (کلاس) : get , getAll
### تعریف روابط : hasOne,belongsTo -> phone , all Others-> articleComments
### نام تریت ها : Dispachable , Notifiable
### نام بلید ها : all.blade.php , all_posts.blade.php
### نام روت ها : sourcename.actionname , photos.edit , users.show_active
### نام مایگریشن : create_users_table , add_columnname_to_tablename_table
### نام کانفیگ و فایل های زبان : articles_enabled
### نام اینترفیس ها: Authenticatable


## هر فیچری که اضافه می شود حتما یک بار با تست مرج شود.

## مرج مستر با تست هر یک هفته یکبار انجام شود.

## فیچرهای بزرگ قبل از پیاده سازی با همکاران همفکری شود

## هر تسک توسط یک نفر انجام شود و پشتیبانی کاربران صرفا توسط ایشان انجام شود

## هر کس هاتفیکس خطا یا اشتباه نوشتاری (اعم از نامگذاری و ... ) خود را انجام دهد

