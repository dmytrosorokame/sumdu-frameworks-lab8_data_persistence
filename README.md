# Spring Boot Books Application

## Lab 8 - Data Persistence with JPA/Hibernate and Flyway

This project demonstrates data persistence in Spring Boot using JPA (Java Persistence API) with Hibernate as the ORM (Object-Relational Mapping) implementation, and Flyway for database schema versioning.

## Overview

A web application for managing a catalog of books and comments. The application uses JPA/Hibernate for object-relational mapping and Flyway for automatic database migrations.

## Technologies

- **Java**: 17
- **Spring Boot**: 3.2.0
- **Spring Data JPA**: Repository abstraction over JPA
- **Hibernate**: JPA implementation (ORM)
- **Flyway**: Database migration and versioning
- **H2 Database**: File-based embedded database
- **Thymeleaf**: Server-side templating

## JPA/Hibernate and ORM in Modern Web Applications

### What is ORM?

**Object-Relational Mapping (ORM)** is a programming technique that converts data between incompatible type systems in object-oriented programming languages and relational databases. It creates a "virtual object database" that can be used from within the programming language.

### Role of JPA/Hibernate

**JPA (Java Persistence API)** is a specification that defines how Java objects should be persisted to relational databases. **Hibernate** is the most popular implementation of this specification.

Key benefits:

- **Abstraction over SQL**: Write Java code instead of SQL queries
- **Entity mapping**: Map Java classes to database tables using annotations
- **Relationship management**: Handle complex relationships (One-to-Many, Many-to-One)
- **Lazy/Eager loading**: Control when related entities are loaded
- **Transaction management**: Automatic transaction handling with `@Transactional`
- **Caching**: First-level and second-level caching for performance

### Why use ORM over raw JDBC?

| Aspect                | JDBC                            | ORM (JPA/Hibernate)        |
| --------------------- | ------------------------------- | -------------------------- |
| Boilerplate           | High (manual ResultSet mapping) | Low (automatic mapping)    |
| Type safety           | Low (string-based SQL)          | High (compile-time checks) |
| Relationships         | Manual join handling            | Automatic via annotations  |
| Maintainability       | Complex queries scattered       | Clean domain model         |
| Database independence | Low                             | High (dialect abstraction) |

## Project Structure

```
src/main/java/sumdu/edu/ua/
├── core/                          # Business logic layer (framework-agnostic)
│   ├── domain/                    # Domain models
│   │   ├── Book.java
│   │   ├── Comment.java
│   │   ├── Page.java
│   │   └── PageRequest.java
│   ├── port/                      # Port interfaces (Hexagonal Architecture)
│   │   ├── CatalogRepositoryPort.java
│   │   └── CommentRepositoryPort.java
│   └── service/                   # Business services
│       ├── BookService.java
│       ├── CommentService.java
│       └── UserService.java
├── persistence/                   # Data persistence layer
│   ├── entity/                    # JPA entities
│   │   ├── BookEntity.java
│   │   ├── CommentEntity.java
│   │   └── UserEntity.java
│   ├── jpa/                       # JPA repository implementations
│   │   ├── JpaBookRepository.java
│   │   └── JpaCommentRepository.java
│   └── repository/                # Spring Data JPA repositories
│       ├── BookRepository.java
│       ├── CommentRepository.java
│       └── UserRepository.java
└── web/                           # Web layer
    ├── controller/                # MVC controllers
    │   ├── BooksController.java
    │   ├── CommentsController.java
    │   └── UserCommentsController.java
    └── service/                   # Web-specific services
        ├── EmailTemplateProcessor.java
        └── MailService.java

src/main/resources/
├── db/migration/                  # Flyway migration scripts
│   ├── V1__init.sql               # Initial schema
│   └── V2__initial_data.sql       # Seed data
├── templates/                     # Thymeleaf templates
│   ├── books.html
│   ├── book-comments.html
│   ├── book-form.html
│   └── user-comments.html
└── application.properties
```

## JPA Entities and Relationships

### Entity Relationship Diagram

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│    BOOKS     │       │   COMMENTS   │       │    USERS     │
├──────────────┤       ├──────────────┤       ├──────────────┤
│ id (PK)      │◄──────│ book_id (FK) │       │ id (PK)      │
│ title        │       │ user_id (FK) │──────►│ username     │
│ author       │       │ id (PK)      │       │ password     │
│ pub_year     │       │ text         │       │ role         │
└──────────────┘       │ created_at   │       └──────────────┘
                       └──────────────┘
```

### BookEntity

```java
@Entity
@Table(name = "books")
public class BookEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String title;

    @Column(nullable = false)
    private String author;

    @Column(name = "pub_year", nullable = false)
    private Integer pubYear;

    @OneToMany(mappedBy = "book", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<CommentEntity> comments = new ArrayList<>();
}
```

### CommentEntity

```java
@Entity
@Table(name = "comments")
public class CommentEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "book_id", nullable = false)
    private BookEntity book;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private UserEntity user;

    @Column(nullable = false, length = 1000)
    private String text;

    @Column(name = "created_at", nullable = false)
    private Instant createdAt;

    @PrePersist
    protected void onCreate() {
        if (createdAt == null) {
            createdAt = Instant.now();
        }
    }
}
```

### UserEntity

```java
@Entity
@Table(name = "users")
public class UserEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String username;

    @Column(nullable = false)
    private String password;

    @Column(nullable = false)
    private String role;

    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<CommentEntity> comments = new ArrayList<>();
}
```

### Key JPA Annotations Used

| Annotation        | Purpose                          |
| ----------------- | -------------------------------- |
| `@Entity`         | Marks class as JPA entity        |
| `@Table`          | Specifies database table name    |
| `@Id`             | Marks primary key field          |
| `@GeneratedValue` | Auto-generates ID values         |
| `@Column`         | Configures column mapping        |
| `@OneToMany`      | Defines one-to-many relationship |
| `@ManyToOne`      | Defines many-to-one relationship |
| `@JoinColumn`     | Specifies foreign key column     |
| `@PrePersist`     | Lifecycle callback before insert |

## Spring Data JPA Repositories

### BookRepository

```java
@Repository
public interface BookRepository extends JpaRepository<BookEntity, Long> {
}
```

### CommentRepository

```java
@Repository
public interface CommentRepository extends JpaRepository<CommentEntity, Long> {
    List<CommentEntity> findByUserId(Long userId);

    @Query("SELECT c FROM CommentEntity c WHERE c.book.id = :bookId " +
           "AND (:author IS NULL OR :author = '' OR c.user.username LIKE CONCAT('%', :author, '%')) " +
           "AND (:since IS NULL OR c.createdAt >= :since) " +
           "ORDER BY c.createdAt DESC")
    Page<CommentEntity> findByBookIdAndFilters(@Param("bookId") Long bookId,
                                                @Param("author") String author,
                                                @Param("since") Instant since,
                                                Pageable pageable);
}
```

### UserRepository

```java
@Repository
public interface UserRepository extends JpaRepository<UserEntity, Long> {
    Optional<UserEntity> findByUsername(String username);
}
```

### Port-Adapter Pattern

The project follows the Port-Adapter (Hexagonal) architecture pattern:

- **Ports** (`CatalogRepositoryPort`, `CommentRepositoryPort`): Interfaces in the core module
- **Adapters** (`JpaBookRepository`, `JpaCommentRepository`): JPA implementations in the persistence module

This separation allows:

- Core business logic to remain framework-agnostic
- Easy replacement of persistence technology
- Better testability with mock implementations

## Flyway Database Migrations

### What is Flyway?

Flyway is a database migration tool that provides:

- **Version control** for database schema
- **Automatic migration** on application startup
- **Consistent environments** across development, testing, and production
- **Migration history** tracking in `flyway_schema_history` table

### Configuration

```properties
# Flyway configuration
spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration
spring.flyway.baseline-on-migrate=true
```

### Migration Scripts

**V1\_\_init.sql** - Initial schema:

```sql
CREATE TABLE IF NOT EXISTS books (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  author VARCHAR(255) NOT NULL,
  pub_year INT NOT NULL
);

CREATE TABLE IF NOT EXISTS users (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL
);

CREATE TABLE IF NOT EXISTS comments (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  book_id BIGINT NOT NULL,
  user_id BIGINT NOT NULL,
  text VARCHAR(1000) NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_comment_book FOREIGN KEY (book_id) REFERENCES books(id) ON DELETE CASCADE,
  CONSTRAINT fk_comment_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

**V2\_\_initial_data.sql** - Seed data with 25 books, 4 users, and sample comments.

### Migration Naming Convention

```
V{version}__{description}.sql

Examples:
- V1__init.sql
- V2__initial_data.sql
- V3__add_book_category.sql
```

## User Comments Page

### New UI Functionality

A dedicated page to view all comments made by a specific user:

- **URL**: `/users/{id}/comments`
- **Controller**: `UserCommentsController`
- **Template**: `user-comments.html`

### UserCommentsController

```java
@Controller
public class UserCommentsController {
    private final CommentService commentService;
    private final UserService userService;

    @GetMapping("/users/{id}/comments")
    public String userComments(@PathVariable Long id, Model model) {
        var user = userService.findById(id);
        if (user == null) {
            return "redirect:/books";
        }
        model.addAttribute("comments", commentService.getCommentsByUser(id));
        model.addAttribute("username", user.getUsername());
        return "user-comments";
    }
}
```

### Features

- Lists all comments by a user
- Shows comment date and text
- Links to the corresponding book page
- Responsive and styled design
- Internationalization support (i18n)

## JPA/Hibernate Configuration

```properties
# JPA/Hibernate configuration
spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

Key settings:

- `ddl-auto=none`: Schema managed by Flyway, not Hibernate
- `show-sql=true`: Log all SQL queries
- `format_sql=true`: Pretty-print SQL in logs

## Screenshots

### H2 Console After Migrations

![H2 Console](screenshots/h2-console.png)

Shows:

- `FLYWAY_SCHEMA_HISTORY` table with migration records
- `BOOKS`, `USERS`, `COMMENTS` tables created by migrations
- Foreign key relationships between tables

### Books List Page

![Books List](screenshots/books-list.png)

Demonstrates:

- Paginated list of books from database
- Hibernate queries in console logs
- Data loaded via JPA repository

### User Comments Page

![User Comments](screenshots/user-comments.png)

Shows:

- User's comment history
- Links to related books
- Date formatting with Thymeleaf

### Hibernate Operation Logs

![Hibernate Logs](screenshots/hibernate-logs.png)

Displays:

- Formatted SQL queries
- Select statements with joins
- Insert/Update operations

## Running the Application

```bash
mvn spring-boot:run
```

**Endpoints**:

- `GET /books` - List books (paginated)
- `GET /books/add` - Show add book form
- `POST /books/add` - Create book
- `GET /books/{id}` - Show book with comments
- `GET /users/{id}/comments` - Show user's comments

**H2 Console** (when enabled):

- URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:file:./data/guest`
- Username: `sa`
- Password: (empty)

## Conclusions

### Advantages of ORM over JDBC

1. **Reduced boilerplate**: No manual ResultSet mapping
2. **Object-oriented approach**: Work with domain objects, not SQL strings
3. **Relationship management**: Automatic handling of joins and foreign keys
4. **Type safety**: Compile-time error detection
5. **Database independence**: Switch databases with configuration change
6. **Caching**: Built-in performance optimization
7. **Transaction management**: Declarative with `@Transactional`

### Advantages of Automatic Database Versioning

1. **Reproducibility**: Same migrations apply across all environments
2. **Version control**: Database changes tracked alongside code
3. **Rollback capability**: Undo migrations if needed
4. **Team collaboration**: No manual SQL script sharing
5. **Audit trail**: `flyway_schema_history` records all changes
6. **Zero-downtime**: Migrations run automatically on deployment

### Importance of Module Architecture (core/persistence/web)

The project follows a clean layered architecture:

| Layer           | Responsibility                | Dependencies              |
| --------------- | ----------------------------- | ------------------------- |
| **core**        | Business logic, domain models | None (framework-agnostic) |
| **persistence** | Data access, JPA entities     | core                      |
| **web**         | Controllers, HTTP handling    | core, persistence         |

**Benefits**:

1. **Separation of concerns**: Each layer has a single responsibility
2. **Testability**: Core logic can be tested without Spring/JPA
3. **Flexibility**: Swap implementations (e.g., replace JPA with MongoDB)
4. **Maintainability**: Changes isolated to specific layers
5. **Hexagonal architecture**: Ports and adapters pattern for clean boundaries
6. **Domain-Driven Design**: Core module contains pure business logic

This architecture ensures the application remains scalable, testable, and maintainable as it grows.
