# Connecting to Google Gemini with Spring AI

This guide shows how to set up a Spring Boot application to use Google Gemini with an API key.

## 1. Add Dependencies

Add the following to your `pom.xml`:

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-starter-model-google-genai</artifactId>
        <version>2.0.0-SNAPSHOT</version>
    </dependency>
</dependencies>

<repositories>
    <repository>
        <id>spring-milestones</id>
        <name>Spring Milestones</name>
        <url>https://repo.spring.io/milestone</url>
        <snapshots>
            <enabled>false</enabled>
        </snapshots>
    </repository>
    <repository>
        <id>spring-snapshots</id>
        <name>Spring Snapshots</name>
        <url>https://repo.spring.io/snapshot</url>
        <releases>
            <enabled>false</enabled>
        </releases>
    </repository>
</repositories>
```

## 2. Configure API Key

In your `src/main/resources/application.properties` (or `application.yml`):

```properties
spring.ai.google.genai.api-key=${GOOGLE_GEMINI_API_KEY}
# Optional: change the model (default is gemini-2.0-flash)
# spring.ai.google.genai.chat.options.model=gemini-1.5-pro
```

## 3. Java Code Example

Using the `ChatClient` fluent API is the recommended way to interact with the model.

```java
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class GeminiApplication {

    public static void main(String[] args) {
        SpringApplication.run(GeminiApplication.class, args);
    }

    @Bean
    public CommandLineRunner runner(ChatClient.Builder builder) {
        return args -> {
            ChatClient chatClient = builder.build();

            String response = chatClient.prompt()
                    .user("Explain the benefits of the Model Context Protocol (MCP) in one sentence.")
                    .call()
                    .content();

            System.out.println("Gemini Response: " + response);
        };
    }
}
```

## How it works:
1.  **Starter:** The `spring-ai-starter-model-google-genai` automatically configures a `GoogleGenAiChatModel` bean.
2.  **API Key:** By providing `spring.ai.google.genai.api-key`, the framework uses the Google Gemini Developer API.
3.  **ChatClient:** Spring AI provides a `ChatClient.Builder` bean that you can use to create a `ChatClient`. This client simplifies the process of sending prompts and receiving responses.
