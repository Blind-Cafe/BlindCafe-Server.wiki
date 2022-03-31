@WebMvcTest 어노테이션을 사용시 다음 내용만 스캔하도록 제한
> - @Controller,
> - @ControllerAdvice,
> - @JsonComponent,
> - Converter / GenericConverter,
> - Filter,
> - WebSecurityConfigurerAdapter,
> - WebMvcConfigurer,
> - HandlerMethodArgumentResolver

그냥 @WebMvcTest를 사용하는 경우 에러 발생
```
Caused by: org.springframework.beans.factory.UnsatisfiedDependencyException:
Unsatisfied dependency expressed through constructor parameter 0; nested exception is org.springframework.beans.factory.NoSuchBeanDefinitionException: No qualifying bean of type '${classInfo}' available: expected at least 1 bean which qualifies as autowire candidate.
```

Controller Layer에 해당하는 내용에만 Test를 집중할 수 있도록 WebSecurityConfigurerAdapter를 스캔 대상에서 제외하고 @WithMockUser를 통해 Mock 인증 사용자를 생성
```
@WebMvcTest(controllers = HelloController.class, 
        excludeFilters = { @ComponentScan.Filter(type = FilterType.ASSIGNABLE_TYPE, classes = SecurityConfig.class) })
public class UserControllerTest() {
    ...
}
```


reference : https://joomn11.tistory.com/87