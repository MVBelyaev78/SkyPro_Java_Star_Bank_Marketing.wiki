## Введение

Кеширование - это механизм хранения часто используемых данных в памяти для уменьшения количества обращений к базе данных
и повышения производительности приложения. 

Caffeine - это высокопроизводительная библиотека кеширования для Java, которая интегрируется с Spring Boot.

## Добавление зависимостей

Добавьте следующие зависимости в ваш pom.xml:

```xml

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-cache</artifactId>
    </dependency>

    <dependency>
        <groupId>com.github.ben-manes.caffeine</groupId>
        <artifactId>caffeine</artifactId>
        <version>3.1.8</version>
    </dependency>
</dependencies>
```

## Базовая настройка

1. Включите кеширование в вашем приложении, добавив аннотацию @EnableCaching в главный класс или класс конфигурации:
    ```java
    @SpringBootApplication
    @EnableCaching
    public class Application {
        public static void main(String[] args) {
            SpringApplication.run(Application.class, args);
        }
    }
    ```
2. Создайте класс конфигурации для настройки кешей:
    ```java
    @Configuration
    public class CacheConfig {
   
        @Bean
        public CacheManager cacheManager() {
            // имена кешей
            CaffeineCacheManager cacheManager = new CaffeineCacheManager(
                    "recommendationRules",
                    "users",
                    "userData",
                    "productData"
            );
            cacheManager.setCaffeine(caffeineConfig());
            return cacheManager;
        }
        
        @Bean
        public Caffeine<Object, Object> caffeineConfig() {
            return Caffeine.newBuilder()
                     .initialCapacity(100)                     // 100 записей
                     .maximumSize(500)                         // максимум 500 записей
                     .expireAfterWrite(10, TimeUnit.MINUTES)   // 10 минут после создания
                     .expireAfterAccess(5, TimeUnit.MINUTES);  // 5 минут после последнего доступа
        }
   }
   ```
### Параметры конфигурации Caffeine

1. `initialCapacity` - начальная емкость кеша 
2. `maximumSize` - максимальное количество записей в кеше
3. `expireAfterWrite` - время жизни записи после создания
4. `expireAfterAccess` - время жизни записи после последнего доступа
5. `refreshAfterWrite` - время после которого запись будет обновлена при следующем доступе

## Настройка разных кешей
```java
@Bean
public CacheManager cacheManager() {
    CaffeineCacheManager cacheManager = new CaffeineCacheManager();
    
    cacheManager.registerCustomCache("users", 
        Caffeine.newBuilder()
            .maximumSize(1000)
            .expireAfterAccess(30, TimeUnit.MINUTES)
            .build());
    
    cacheManager.registerCustomCache("products", 
        Caffeine.newBuilder()
            .maximumSize(500)
            .expireAfterWrite(1, TimeUnit.HOURS)
            .build());
    
    return cacheManager;
}
```

## Аннотации для кеширования

### @Cacheable

Сохраняет результат метода в кеше. При последующих вызовах с теми же параметрами возвращает значение из кеша.
```java
@Cacheable(value = "users", key = "#id")
public User getUserById(Long id) {
    return userRepository.findById(id);
}
```
### @CachePut
Обновляет кеш новым результатом метода. Всегда выполняет метод и обновляет кеш.
```java
@CachePut(value = "users", key = "#user.id")
public User updateUser(User user) {
    return userRepository.save(user);
}
```
### @CacheEvict
Удаляет запись из кеша. Используется при изменении или удалении данных.
```java
@CacheEvict(value = "users", key = "#id")
public void deleteUser(Long id) {
    userRepository.deleteById(id);
}
```

### Общие параметры для всех аннотаций кеширования
1. `value` - указывает имена кешей, в которых будут храниться данные
2. `key` - определяет ключ кеширования на основе параметров метода
3. `condition` - условие, при котором кеширование применяется (проверяется ДО выполнения метода)
4. `unless` - условие, при котором кеширование НЕ применяется (проверяется ПОСЛЕ выполнения метода)
5. ...

## Практические примеры
### Кеширование запросов к базе данных
```java
@Service
public class UserService {
    
    @Cacheable(value = "users", key = "#id", unless = "#result == null")
    public User getUserById(Long id) {
        return userRepository.findById(id).orElse(null);
    }
    
    @Cacheable(value = "usersByEmail", key = "#email", unless = "#result == null")
    public User getUserByEmail(String email) {
        return userRepository.findByEmail(email);
    }
    
    @CacheEvict(value = {"users", "usersByEmail"}, key = "#user.id")
    public User updateUser(User user) {
        return userRepository.save(user);
    }
}
```

### Работа с коллекциями
```java
@Service
public class ProductService {
    
    @Cacheable(value = "productData")
    public List<Product> getAllProducts() {
        return productRepository.findAll();
    }
}
```

## Обработка исключений NumberFormatException и EmptyResultDataAccessException
### Универсальный обработчик исключений
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(NumberFormatException.class)
    public ResponseEntity<String> handleNumberFormatException(NumberFormatException ex) {
        return ResponseEntity.badRequest()
                .body("Invalid number format: " + ex.getMessage());
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<String> handleIllegalArgumentException(IllegalArgumentException ex) {
        return ResponseEntity.badRequest()
                .body("Invalid input: " + ex.getMessage());
    }

    @ExceptionHandler(EmptyResultDataAccessException.class)
    public ResponseEntity<String> handleEmptyResultDataAccessException(EmptyResultDataAccessException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body("Requested resource not found");
    }
}
```
## Рекомендации
### Ключи кеширования
- Используйте простые и понятные ключи
- Убедитесь, что ключи уникальны для разных данных

### Стратегии кеширования
- Кешируйте часто читаемые, редко изменяемые данные
- Устанавливайте адекватное время жизни записей
- Регулярно очищайте кеш при изменении данных

### Обработка исключительных ситуаций
- Используйте `unless` для исключения null-значений из кеша
- Обрабатывайте исключения, чтобы не нарушать работу приложения
