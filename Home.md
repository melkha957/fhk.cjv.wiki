Welcome to the fhk.cjv wiki!import random

def start_game():
    print("🤖 Добро пожаловать в игру 'Угадай число'!")
    print("Я загадал число от 1 до 100. Попробуй его угадать!")
    
    # Загадываем случайное число
    secret_number = random.randint(1, 100)
    attempts = 0
    
    while True:
        try:
            # Получаем ввод от пользователя
            guess = int(input("\nВведите ваше число: "))
            attempts += 1
            
            # Проверяем условия
            if guess < secret_number:
                print("📉 Слишком мало! Попробуй число побольше.")
            elif guess > secret_number:
                print("📈 Слишком много! Попробуй число поменьше.")
            else:
                print(f"🎉 Поздравляю! Вы угадали число {secret_number} за {attempts} попыток!")
                break
        except ValueError:
            print("❌ Пожалуйста, введите корректное целое число.")

if __name__ == "__main__":
    start_game()

