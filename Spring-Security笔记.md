# 5. Java Configuration

Spring3.1加入了java配置的支持. 

Spring Security 3.2加入了Spring Security的java配置支持，无需使用任何XML即可轻松配置Spring Security。



### 5.1 基础配置

第一步：创建java配置类。

```
package com.example.demo.conf;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.config.annotation.authentication.builders.AuthenticationManagerBuilder;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.web.util.matcher.AntPathRequestMatcher;

@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
	/**
	 *  在内存在设置角色User(名称：user，密码：1234)
	 * @param auth
	 * @throws Exception
	 */
	@Autowired
	public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {
		auth.inMemoryAuthentication().withUser("user").password("1234").roles("USER");
	}
}
```

**注意：配置类必须添加@EnableWebSecurity注解**

第二步：加载配置类

```
package com.example.demo.conf;

import org.springframework.security.web.context.AbstractSecurityWebApplicationInitializer;

public class SecurityWebApplicationInitializer extends AbstractSecurityWebApplicationInitializer {

	public SecurityWebApplicationInitializer() {
		super(WebSecurityConfig.class);
	}
}
```



### 5.2 HttpSecurity

使用`WebSecurityConfigurerAdapter`的`configure(HttpSecurity http)`方法对所有的用户进行验证。

```
protected void configure(HttpSecurity http) throws Exception {
	http
		// 所有请求都要认证
		.authorizeRequests()
			.anyRequest().authenticated()
			.and()//相当于XML标签的关闭
		// 使用表单登录认证
		.formLogin()
			.and()
		.httpBasic();
	//禁用csrf
	http.csrf().disable(); 
}
  
```



###  5.3 Java 配置和表单登录

Spring提供了默认的登录页面，用户也可以自定义一个登录页面，但需要修改配置类

```
protected void configure(HttpSecurity http) throws Exception {
	http
		.authorizeRequests()
			.anyRequest().authenticated()
			.and()
		.formLogin()
			//登录请求URL
			.loginPage("/login") 
			.permitAll();        
}
```

注意：

- 登录名参数必须被命名为*username*    
- 密码参数必须被命名为*password*
- 提交的action必须是login 
- 提交方式为POST，由系统实现



### 5.4 验证请求

给`http.authorizeRequests()`添加多个子节点来指定多个定制需求。例如：

```
 protected void configure(HttpSecurity http) throws Exception {
 	http
 		.authorizeRequests()
 			//任何用户都可以访问/signup和/about
 			.antMatchers("/signup", "/about")
 			.permitAll()
 			// 只有ADMIN角色才能访问/admin
 			.antMatchers("/admin/**")
 			.hasRole("ADMIN") 
 			.anyRequest()
 		.authenticated() 
 			.and()
 		.formLogin() 
 			.loginPage("/login") 
 			.permitAll(); 
  }
```

###  

### 5.5 处理登出

Security自我带注销功能。默认是访问URL`/logout`将注销登陆的用户，用户同样可以定制注销功能：

```
protected void configure(HttpSecurity http) throws Exception {
	http
		//提供注销支持，使用WebSecurityConfigurerAdapter会		自动被应用。
		.logout()                                                      //设置触发注销操作的URL (默认是/logout). 如果				CSRF内启用（默认是启用的）的话这个请求的方式被限			  定为POST
			.logoutUrl("/my/logout")                                  //注销之后跳转的URL。默认是/login?logout       
			.logoutSuccessUrl("/my/index")                            //自定义 LogoutSuccessHandler。如果指定了这个选			 项那么logoutSuccessUrl()的设置会被忽略         
			.logoutSuccessHandler(logoutSuccessHandler)              //指定是否在注销时让HttpSession无效。 默认设置为 			 true。		               
			.invalidateHttpSession(true)                              //添加一个LogoutHandler.默认							SecurityContextLogoutHandler会被添加为最后一个               LogoutHandler。               
			.addLogoutHandler(logoutHandler)                           //允许指定在注销成功时将移除的cookie。         
			.deleteCookies(cookieNamesToClear)                        .and()
		...
}
```

一般来说，为了定制注销功能，可以添加 `LogoutHandler`和`LogoutSuccessHandler`的实现。



### 5.6 验证

#### 内存中的身份验证

配置多个用户：

```
@Autowired
public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {
	auth
		.inMemoryAuthentication()
			.withUser("user").password("password").roles("USER").and()
			.withUser("admin").password("password").roles("USER", "ADMIN");
}
```

#### JDBC 验证

需预先已经在应用程序中定义好了`DataSource`

```
@Autowired
private DataSource dataSource;

@Autowired
public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {
	auth
		.jdbcAuthentication()
			.dataSource(dataSource)
			.withDefaultSchema()
			.withUser("user").password("password").roles("USER").and()
			.withUser("admin").password("password").roles("USER", "ADMIN");
}
```

#### LDAP 验证

```
@Autowired
private DataSource dataSource;

@Autowired
public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {
	auth
		.ldapAuthentication()
			.userDnPatterns("uid={0},ou=people")
			.groupSearchBase("ou=groups");
}
```

users.ldif

```
dn: ou=groups,dc=springframework,dc=org
objectclass: top
objectclass: organizationalUnit
ou: groups

dn: ou=people,dc=springframework,dc=org
objectclass: top
objectclass: organizationalUnit
ou: people

dn: uid=admin,ou=people,dc=springframework,dc=org
objectclass: top
objectclass: person
objectclass: organizationalPerson
objectclass: inetOrgPerson
cn: Rod Johnson
sn: Johnson
uid: admin
userPassword: password

dn: uid=user,ou=people,dc=springframework,dc=org
objectclass: top
objectclass: person
objectclass: organizationalPerson
objectclass: inetOrgPerson
cn: Dianne Emu
sn: Emu
uid: user
userPassword: password

dn: cn=user,ou=groups,dc=springframework,dc=org
objectclass: top
objectclass: groupOfNames
cn: user
uniqueMember: uid=admin,ou=people,dc=springframework,dc=org
uniqueMember: uid=user,ou=people,dc=springframework,dc=org

dn: cn=admin,ou=groups,dc=springframework,dc=org
objectclass: top
objectclass: groupOfNames
cn: admin
uniqueMember: uid=admin,ou=people,dc=springframework,dc=org
```

#### AuthenticationProvider

通过一个自定义的`AuthenticationProvider`为bean定义自定义身份验证。 

```
@Bean
public SpringAuthenticationProvider springAuthenticationProvider() {
	return new SpringAuthenticationProvider();
}
```

#### UserDetailsService

通过一个自定义的`UserDetailsService`为bean定义自定义身份验证。 

```
@Bean
public SpringDataUserDetailsService springDataUserDetailsService() {
	return new SpringDataUserDetailsService();
}
```

通过让`passwordencoder`为bean自定义密码如何编码。 例如，使用BCrypt：

```
@Bean
public BCryptPasswordEncoder passwordEncoder() {
	return new BCryptPasswordEncoder();
}
```

#### 

### 5.7 多个HttpSecurity

- Security可以配置多个HttpSecurity实例，方法有：
- 正常的配置验证。   
-  创建一个WebSecurityConfigurerAdapter，包含一个@Order注解，用来指定个哪一个WebSecurityConfigurerAdapter更优先。    http.antMatcher指出，这个HttpSecurity只应用到以/api/开头的URL上。    

- 创建另外一个WebSecurityConfigurerAdapter实例。用于不以/api/开头的URL，这个配置的顺序在ApiWebSecurityConfigurationAdapter之后，因为他没有指定@Order值为1(没有指定@Order默认会被放到最后).



```
@EnableWebSecurity
public class MultiHttpSecurityConfig {
	@Autowired
	public void configureGlobal(AuthenticationManagerBuilder auth) { 
		auth
			.inMemoryAuthentication()
				.withUser("user").password("password").roles("USER").and()
				.withUser("admin").password("password").roles("USER", "ADMIN");
	}

	@Configuration
	@Order(1)                                                        
	public static class ApiWebSecurityConfigurationAdapter extends WebSecurityConfigurerAdapter {
		protected void configure(HttpSecurity http) throws Exception {
			http
				.antMatcher("/api/**")                               
				.authorizeRequests()
					.anyRequest().hasRole("ADMIN")
					.and()
				.httpBasic();
		}
	}

	@Configuration                                                   
	public static class FormLoginWebSecurityConfigurerAdapter extends WebSecurityConfigurerAdapter {

		@Override
		protected void configure(HttpSecurity http) throws Exception {
			http
				.authorizeRequests()
					.anyRequest().authenticated()
					.and()
				.formLogin();
		}
	}
}
```



### 5.8方法安全

#### EnableGlobalMethodSecurity

使用`@EnableGlobalMethodSecurity`注解来启用基于注解的安全性。例如下面会启用Spring的`@Secured`注解。

```
@EnableGlobalMethodSecurity(securedEnabled = true)
public class MethodSecurityConfig {
// ...
}
```

添加一个注解到一个方法（或者一个类或者接机）会限制对相应方法的访问。

```
public interface BankService {

@Secured("IS_AUTHENTICATED_ANONYMOUSLY")
public Account readAccount(Long id);

@Secured("IS_AUTHENTICATED_ANONYMOUSLY")
public Account[] findAccounts();

@Secured("ROLE_TELLER")
public Account post(Account account, double amount);
}
```

使用如下代码启用JSR-250注解的支持

```
@EnableGlobalMethodSecurity(jsr250Enabled = true)
public class MethodSecurityConfig {
// ...
}

```



要使用基于表达书的语法，可以使用：

```
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class MethodSecurityConfig {
// ...
}

```

ava代码如下：

```
public interface BankService {

@PreAuthorize("isAnonymous()")
public Account readAccount(Long id);

@PreAuthorize("isAnonymous()")
public Account[] findAccounts();

@PreAuthorize("hasAuthority('ROLE_TELLER')")
public Account post(Account account, double amount);
}

```

#### GlobalMethodSecurityConfiguration

需要执行一些比`@EnableGlobalMethodSecurity`注解允许的更复杂的操作时，可以扩展`GlobalMethodSecurityConfiguration`确保`@EnableGlobalMethodSecurity`注解出现在子类。

```
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class MethodSecurityConfig extends GlobalMethodSecurityConfiguration {
	@Override
	protected MethodSecurityExpressionHandler createExpressionHandler() {
		// ... create and return custom MethodSecurityExpressionHandler ...
		return expressionHandler;
	}
}

```



### 5.9已配置对象的后续处理

Spring Security引入了`ObjectPostProcessor`概念，用来在进行高级配置时替换java配置。

例如：如果想在`filterSecurityPublishAuthorizationSuccess`里配置`FilterSecurityInterceptor`属性，可以像下面一样：

```
@Override
protected void configure(HttpSecurity http) throws Exception {
	http
		.authorizeRequests()
			.anyRequest().authenticated()
			.withObjectPostProcessor(new ObjectPostProcessor<FilterSecurityInterceptor>() {
				public <O extends FilterSecurityInterceptor> O postProcess(
						O fsi) {
					fsi.setPublishAuthorizationSuccess(true);
					return fsi;
				}
			});
}

```



### 5.10 Custom DSLs

Spring Security支持自定义的DSL。

实现像HttpSecurity.authorizeRequests（）这样的方法。

```
public class MyCustomDsl extends AbstractHttpConfigurer<CorsConfigurerMyCustomDsl, HttpSecurity> {
	private boolean flag;

	@Override
	public void init(H http) throws Exception {
		// any method that adds another configurer
		// must be done in the init method
		http.csrf().disable();
	}

	@Override
	public void configure(H http) throws Exception {
		ApplicationContext context = http.getSharedObject(ApplicationContext.class);

		// here we lookup from the ApplicationContext. You can also just create a new instance.
		MyFilter myFilter = context.getBean(MyFilter.class);
		myFilter.setFlag(flag);
		http.addFilterBefore(myFilter, UsernamePasswordAuthenticationFilter.class);
	}

	public MyCustomDsl flag(boolean value) {
		this.flag = value;
		return this;
	}

	public static MyCustomDsl customDsl() {
		return new MyCustomDsl();
	}
}
```

使用自定义DSL：

```
@EnableWebSecurity
public class Config extends WebSecurityConfigurerAdapter {
	@Override
	protected void configure(HttpSecurity http) throws Exception {
		http
			.apply(customDsl())
				.flag(true)
				.and()
			...;
	}
}
```

代码按以下顺序调用：

1. 调用`Config`配置方法中的代码
2. 调用MyCustomDsl的init方法中的代码
3. 调用MyCustomDsl的配置方法中的代码
4. 可以向WebSecurityConfiguerAdapter默认使用的SpringFactories添加MyCustomDsl。 

例如，在名为META-INF / spring.factories的类路径中创建资源

```
org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer = sample.MyCustomDsl
```

禁用默认的用户：

```
@EnableWebSecurity
public class Config extends WebSecurityConfigurerAdapter {
	@Override
	protected void configure(HttpSecurity http) throws Exception {
		http
			.apply(customDsl()).disable()
			...;
	}
}
```
