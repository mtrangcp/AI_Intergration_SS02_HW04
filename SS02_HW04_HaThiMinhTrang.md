### `build.gradle`

```gradle
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.4.5'
    id 'io.spring.dependency-management' version '1.1.7'
}

dependencies {
    implementation platform("org.springframework.ai:spring-ai-bom:1.0.0")

    implementation "org.springframework.ai:spring-ai-starter-model-ollama"
    implementation "org.springframework.ai:spring-ai-starter-model-openai"

    implementation "org.springframework.boot:spring-boot-starter-web"
}
```

### `application.properties`

```properties
spring.application.name=hybrid-ai-demo
spring.profiles.active=local
```

### `application-local.properties`

```properties
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b
```

### `application-cloud.properties`

```properties
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

### Chạy Cloud

Linux/macOS:

```bash
export OPENROUTER_API_KEY=your_key
./gradlew bootRun --args='--spring.profiles.active=cloud'
```

Windows PowerShell:

```powershell
$env:OPENROUTER_API_KEY="your_key"
./gradlew bootRun --args="--spring.profiles.active=cloud"
```

**Ý chính:** `local` → Ollama; `cloud` → OpenRouter thông qua OpenAI-compatible API. API key chỉ lấy từ biến môi trường, **không hardcode**.
