# Project


# getThemes.php - {themes}:
Повертає всі теми з бази данних

# update_taks.php?taskID=1&name=1&image=url&var1=1&var2=2&var3=3&var4=4&correct=1 - {true/false}:
Повертає true - якщо зміг оновити задвання
Повертає false - якщо не зміг оновити завдання

# get_tasks_from_themes.php?themeID=1 - {name,image,var1,var2,var3,var4,correct}:
Находить всі завдання по заданій id темі, де name - назва завдання, image - малюнок до завдання(не заджи є), var1 - 1 варіант віповіді, var2 - 2 варіант віповіді, var3 - 3 варіант віповіді, var4 - 4 варіант віповіді, correct - правильна відповідь(1,2,3,4)

# delete_task.php?taskID:
Видалити завдання по його id

# save_results.php?userID=-1&taskID=[1,2,3]&var=[1,2,1] - {[0,0,1]}:
Зберігає результати відповідей коричтувача, і також повертає масив, з списком проверіних завданя. Де 1 - правильно, 2 - не правильно

# get_tasks.php?sessionID=1 - {taskID,name,image,var1,var2,var3,var4}:
Повертає всі завдання заданої сессії

# check_log_user.php?user_name="1"&password=123 - {true/false}:
Провіряє чи існує користувач з таким логіном та паролем, якщо все правильно заходить в акаунт

# check_reg_user.php?user_name="1"&password=123&firstName=""&lastName=""&image=url&email=""&userType="" - {true/false}:
Провіряє чи існує користувач з таким же логіном і провіряєм чи пароль менше 3 символів, якщо ні то реєструєм користувача

# create_brif?name=""&descriptiom=""&image=url&cost=999999&classes=[1,2,3,4,5] - {true/false}:
Створюємо анкету викладача, за ім'ям анкети, опису, зображенню в анкеті, ціною, та класами, якими займається викладач. Повертає значення true, якщо анкета створилася. Повертає false, якщо виникла проблема.
