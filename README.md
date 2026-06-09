import os
папка = "input"
for имя in os.listdir(папка):
    старый_путь = os.path.join(папка, имя)
        if os.path.isdir(старый_путь):
        continue
    имя_без_расширения, расширение = os.path.splitext(имя)
    новое_имя = имя_без_расширения.strip().replace(" ", "_") + расширение
    новый_путь = os.path.join(папка, новое_имя)    
    if имя != новое_имя:
        if os.path.exists(новый_путь):
            os.remove(новый_путь)
        os.rename(старый_путь, новый_путь)
        print(f"Переименован: {имя} -> {новое_имя}")
print("Готово!")
