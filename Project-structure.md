## Directories structure

```
.
└── src
    ├── main
          ├── com.dsrm.dsrmbackend
                       ├── controllers
                              ├── errors
                       ├── dto
                       ├── mappers
                       ├── services
                              ├── impl
                       ├── entities
                       ├── repositories
                              ├── impl
                       ├── utils
                       ├── validation
                              ├── validators
                       ├── exceptions
                       ....
    ├── test
```

<ins><b>If we are overriding or extending spring functionalities or other libraries it is good to stick of package naming used by this library. </b></ins>

## ***main***

Directory containing all application classes.

### ***controllers***

Package containing all controllers. In subpackage ***errors*** we store controller error handlers.

### ***dto***

Package containing all dtos (Data transfer objects).

### ***mappers***

Package containing all mappers.

### ***services***

Package containing all services. If we are using interfaces in ***impl*** subpackage we are storing implementation and in ***services*** interfaces 

### ***entites***

Package containing all entites which are represents our data layer.

### ***repositories***

Package containing all repositories. If we need to extend our jpa repositories then implementation we put in ***impl***

### ***entites***

Package containing all util and helper classes.

### ***validation***

Package containing all classes required for validation. In ***validators*** subpackage we put implementation of validators.

### ***exceptions***

Package containing all custom exceptions.

## ***test***

Directory containing all application tests. They should have the same packages as the classes in main.

