# Minecraft AI Keybind — Fabric 1.21.11

Клиентский Fabric-мод для Minecraft 1.21.11. По умолчанию окно ИИ открывается на клавишу `.` на английской раскладке.

## Что сделано

- Регистрация клавиши через `KeyBindingHelper`.
- Клавиша по умолчанию: `GLFW_KEY_PERIOD`, то есть точка `.`.
- Клавишу можно поменять в Minecraft: `Options -> Controls -> Key Binds -> Minecraft AI -> Open AI Assistant`.
- Открывается экран ИИ-помощника.
- Внутри есть поле ввода, кнопка `Send`, отправка через Enter и кнопка `Reload config`.
- Подключен настоящий OpenAI-compatible HTTP-клиент через Java `HttpClient`.
- Мод автоматически создает файл настроек: `.minecraft/config/minecraft_ai.json`.
- В запрос к ИИ можно отправлять игровой контекст: координаты, HP, голод, измерение, биом, время мира, погоду и предмет в руке.

## Важное про API-ключ

Не вставляй API-ключ прямо в Java-код и не отправляй никому свой `minecraft_ai.json`.
Ключ хранится только локально в `.minecraft/config/minecraft_ai.json`.

После первого запуска Minecraft появится файл:

```text
.minecraft/config/minecraft_ai.json
```

Пример для OpenAI:

```json
{
  "baseUrl": "https://api.openai.com/v1/chat/completions",
  "apiKey": "PASTE_YOUR_API_KEY_HERE",
  "model": "gpt-4.1-mini",
  "systemPrompt": "Ты ИИ-помощник внутри Minecraft. Отвечай кратко, по делу, на языке игрока. Если игрок спрашивает про ситуацию в игре, учитывай game context. Не выдумывай факты о сервере, которых нет в контексте.",
  "maxTokens": 450,
  "temperature": 0.4,
  "timeoutSeconds": 35,
  "sendGameContext": true,
  "maxStoredMessages": 14
}
```

Пример для OpenRouter:

```json
{
  "baseUrl": "https://openrouter.ai/api/v1/chat/completions",
  "apiKey": "PASTE_YOUR_OPENROUTER_KEY_HERE",
  "model": "openai/gpt-4.1-mini",
  "systemPrompt": "Ты ИИ-помощник внутри Minecraft. Отвечай кратко, по делу.",
  "maxTokens": 450,
  "temperature": 0.4,
  "timeoutSeconds": 35,
  "sendGameContext": true,
  "maxStoredMessages": 14
}
```

Пример для локального OpenAI-compatible сервера, например LM Studio:

```json
{
  "baseUrl": "http://localhost:1234/v1/chat/completions",
  "apiKey": "",
  "model": "local-model",
  "systemPrompt": "Ты ИИ-помощник внутри Minecraft. Отвечай кратко, по делу.",
  "maxTokens": 450,
  "temperature": 0.4,
  "timeoutSeconds": 35,
  "sendGameContext": true,
  "maxStoredMessages": 14
}
```

Если ты изменил конфиг во время игры, нажми `Reload config` в окне ИИ.

## Как собрать

Нужна Java 21.

```bash
gradle build
```

После сборки JAR будет здесь:

```text
build/libs/minecraft-ai-keybind-1.0.0.jar
```

Его нужно положить в папку:

```text
.minecraft/mods
```

Также нужен установленный Fabric Loader для Minecraft 1.21.11 и Fabric API под 1.21.11.

## Главные файлы

```text
src/main/java/ru/wqkcpf/minecraftai/MinecraftAiClient.java
src/main/java/ru/wqkcpf/minecraftai/screen/AiAssistantScreen.java
src/main/java/ru/wqkcpf/minecraftai/ai/OpenAiCompatibleClient.java
src/main/java/ru/wqkcpf/minecraftai/ai/GameContextBuilder.java
src/main/java/ru/wqkcpf/minecraftai/config/MinecraftAiConfig.java
src/main/resources/fabric.mod.json
src/main/resources/assets/minecraft_ai/lang/ru_ru.json
src/main/resources/assets/minecraft_ai/lang/en_us.json
```

## Ограничения

Это клиентский мод. Он не должен использоваться для обхода правил серверов, автоматизации PvP или чит-функций. Он просто открывает окно и отправляет текстовый запрос в API.
