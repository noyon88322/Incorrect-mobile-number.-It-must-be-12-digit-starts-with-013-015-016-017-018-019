# Incorrect-mobile-number.-It-must-be-12-digit-starts-with-013-015-016-017-018-019

```bash


Step 1: 
## Open bkash.php (আপনার plugin folder-এ)
#2  খুঁজুন এই লাইন:
$validate_number = preg_match( '/^01[1-9]\d{8}$/', $match_number );
#3 পরিবর্তন করুন এইভাবে:
$validate_number = preg_match( '/^01(3|4|5|6|7|8|9)\d{8}$/', $match_number );





```
