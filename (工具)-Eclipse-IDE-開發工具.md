[[_TOC_]]

# 參考配置

Ref. [匯入配置(含自動排版).epf](uploads/71ba857b693a7439cec6c28439c5a0b1/eclipse%E9%85%8D%E7%BD%AE.epf)

# 熱佈署

> `以下設定(以 Jxc 為例)，僅在開發中執行才有效!`
>
> # Config
>
> > ## bootstrap.yml
> >
> > <details>
> > <summary>
> >
> > spring屬性：**thymeleaf**、**devtools**
> >
> > </summary>
> >  加上屬性，以便開啟以devtools開發者模式啟動熱佈署
> >
> > ```
> >       thymeleaf:
> >          cache: false
> >       devtools:
> >          restart:
> >          enabled: true
> >          additional-paths: src/main/java
> > ```
> >
> > ![image](uploads/8b09f6050f638341dd2e248aaca53a54/image.png)
> >
> > </details>
> >
> > ## pom.xml
> >
> > <details>
> > <summary>管理設定</summary>
> >
> > ```
> >	<dependency>
> >		<groupId>org.springframework.boot</groupId>
> >		<artifactId>spring-boot-devtools</artifactId>
> >		<option>true</option>
> >	</dependency>
> >	<bulid>
> >		<plugins>
> >			<plugin>
> >				<groupId>org.springframework.boot</groupId>
> >				<artifactId>spring-boot-maven-plugin</artifactId>
> >				<configuration>
> >					<fork>true</fork>
> >				</configuration>
> >			</plugin>
> >		</plugins>
> >	</bulid>
> > ```
> >
> > ![image](uploads/916adc73ff0ca54f38da390f581034af/image.png)
> >
> > </details>
> >
> > ## 程式啟動
> >
> > <details>
> > <summary>預設系統參數</summary>
> >
> > _System.setProperty("**spring.devtools.restart.enabled**", "> **false**");_
> >
> > 參考資源： [Spring Boot Developer tools](https://docs.spring.io/spring-boot/docs/1.5.16.RELEASE/reference/html/using-boot-devtools.html) ![image](uploads/adecbcd301493b66cd16be91932f6275/image.png)
> >
> > </details>
> >
