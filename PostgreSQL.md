Enum mapping - PostgreSQL

BaseEntity.java
```
import jakarta.persistence.Column;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.MappedSuperclass;
import jakarta.persistence.Version;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.ToString;
import lombok.experimental.SuperBuilder;

@MappedSuperclass
@NoArgsConstructor
@SuperBuilder
@Data
public abstract class BaseEntity implements Serializable {
    private static final long serialVersionUID = 1L;

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(nullable = false, updatable = false)
    @ToString.Exclude
    protected Long id;

    // @NotNull
    @Version
    protected Long version;
}
```
BeseAuditEntity.java
```
import jakarta.persistence.MappedSuperclass;
import jakarta.validation.constraints.NotNull;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.ToString;
import lombok.experimental.SuperBuilder;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.io.Serializable;
import java.time.Instant;

@MappedSuperclass
@NoArgsConstructor
@SuperBuilder
@Data
@ToString(callSuper = true)
public abstract class BeseAuditEntity extends BaseEntity implements Serializable {
    private static final long serialVersionUID = 1L;

    @NotNull
    @CreationTimestamp
    protected Instant dateCreated = Instant.now();

    @NotNull
    @UpdateTimestamp
    protected Instant lastUpdated = Instant.now();

    // protected String createdBy;
    // protected String updatedBy;
}
```
Person.java

```
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.Table;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.ToString;
import lombok.experimental.SuperBuilder;

import java.util.UUID;

@Entity
@Table(name = "people")
@NoArgsConstructor
@SuperBuilder
@Data
@ToString(callSuper = true)
public class Person extends BeseAuditEntity {
    private static final long serialVersionUID = 1L;

    private String name;

    @Enumerated(EnumType.STRING)
    @Builder.Default
    private Gender gender = Gender.MALE;
}

```
In addition to the above `@Enumerated(EnumType.STRING)` for it to work, you also need to set the implicit cast to varchar. Otherwise PostgreSQL expects explicit cast for the field and queries wont work.
```
CREATE TYPE gender_type AS ENUM('MALE', 'FEMALE'); -- create enum type
CREATE CAST (varchar AS gender_type) WITH INOUT AS IMPLICIT; -- create implicit cast to varchar
```