# 目錄

- [參考配置](#參考配置)

- [熱佈署](#熱佈署)
    
- [Config](#Config)
    
  - [bootstrap.yml](#bootstrap.yml)
    
  - [pom.xml](#pom.xml)

  - [程式啟動](#程式啟動)

# 參考配置

<p>
  <details>
    <summary>匯入配置(含自動排版)</summary>

-  [匯入配置(含自動排版).epf](...)

#Mon May 15 09:49:34 CST 2023
\!/=
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.builder.resourceCopyExclusionFilter=
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.codeComplete.argumentPrefixes=
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.codeComplete.argumentSuffixes=
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.codeComplete.fieldPrefixes=
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.codeComplete.fieldSuffixes=
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.codeComplete.localPrefixes=
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.codeComplete.localSuffixes=
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.codeComplete.staticFieldPrefixes=
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.codeComplete.staticFieldSuffixes=
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.codeComplete.staticFinalFieldPrefixes=
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.codeComplete.staticFinalFieldSuffixes=
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.compiler.codegen.inlineJsrBytecode=enabled
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.compiler.codegen.targetPlatform=1.8
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.compiler.compliance=1.8
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.compiler.problem.assertIdentifier=error
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.compiler.problem.enablePreviewFeatures=disabled
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.compiler.problem.enumIdentifier=error
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.compiler.problem.reportPreviewFeatures=warning
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.compiler.release=disabled
/instance/org.eclipse.jdt.core/org.eclipse.jdt.core.compiler.source=1.8
/instance/org.eclipse.jdt.debug/org.eclipse.jdt.debug.PREF_JAVA_LOGICAL_STRUCTURES=
/instance/org.eclipse.jdt.launching/org.eclipse.jdt.launching.PREF_DEFAULT_ENVIRONMENTS_XML=<?xml version\="1.0" encoding\="UTF-8" standalone\="no"?>\r\n<defaultEnvironments>\r\n    <defaultEnvironment environmentId\="JavaSE-1.8" vmId\="57,org.eclipse.jdt.internal.debug.ui.launcher.StandardVMType13,1628035533607"/>\r\n</defaultEnvironments>\r\n
/instance/org.eclipse.jdt.launching/org.eclipse.jdt.launching.PREF_VM_XML=<?xml version\="1.0" encoding\="UTF-8" standalone\="no"?>\r\n<vmSettings defaultVM\="57,org.eclipse.jdt.internal.debug.ui.launcher.StandardVMType13,1628035533607" defaultVMConnector\="">\r\n    <vmType id\="org.eclipse.jdt.internal.debug.ui.launcher.StandardVMType">\r\n        <vm id\="1628035533607" name\="jdk1.8.0_271" path\="C\:\\Program Files\\Java\\jdk1.8.0_271\\jre"/>\r\n    </vmType>\r\n</vmSettings>\r\n
/instance/org.eclipse.jdt.ui/org.eclipse.jdt.ui.exception.name=e
/instance/org.eclipse.jdt.ui/org.eclipse.jdt.ui.formatterprofiles.version=21
/instance/org.eclipse.jdt.ui/org.eclipse.jdt.ui.gettersetter.use.is=true
/instance/org.eclipse.jdt.ui/org.eclipse.jdt.ui.ignorelowercasenames=true
/instance/org.eclipse.jdt.ui/org.eclipse.jdt.ui.importorder=java;javax;org;com;
/instance/org.eclipse.jdt.ui/org.eclipse.jdt.ui.ondemandthreshold=99
/instance/org.eclipse.jdt.ui/org.eclipse.jdt.ui.overrideannotation=true
/instance/org.eclipse.jdt.ui/org.eclipse.jdt.ui.staticondemandthreshold=99
/instance/org.eclipse.jdt.ui/org.eclipse.jdt.ui.text.custom_code_templates=<?xml version\="1.0" encoding\="UTF-8" standalone\="no"?><templates><template autoinsert\="false" context\="typecomment_context" deleted\="false" description\="Comment for created types" enabled\="true" id\="org.eclipse.jdt.ui.text.codetemplates.typecomment" name\="typecomment">/**\r\n * \r\n * @author ${user}\r\n * @since ${currentDate\:date('yyyy-MM-dd')}\r\n * ${tags}\r\n */</template><template autoinsert\="false" context\="methodcomment_context" deleted\="false" description\="Comment for non-overriding methods" enabled\="true" id\="org.eclipse.jdt.ui.text.codetemplates.methodcomment" name\="methodcomment">/**\r\n * ${tags}\r\n * \r\n * @author ${user}\r\n * @since ${currentDate\:date('yyyy-MM-dd')}\r\n */</template><template autoinsert\="false" context\="modulecomment_context" deleted\="false" description\="Comment for modules" enabled\="true" id\="org.eclipse.jdt.ui.text.codetemplates.modulecomment" name\="modulecomment">/**\r\n * @author ${user}\r\n *\r\n * ${tags}\r\n * \r\n */</template></templates>
/instance/org.eclipse.jdt.ui/org.eclipse.jdt.ui.visibility.order=B,V,R,D,
/instance/org.eclipse.jdt.ui/outlinesortoption=T,SF,SI,SM,F,I,C,M,
/instance/org.eclipse.ui.workbench/org.eclipse.ui.commands=<?xml version\="1.0" encoding\="UTF-8"?>\r\n<org.eclipse.ui.commands/>
@org.eclipse.jdt.core=3.25.0.v20210223-0522
@org.eclipse.jdt.debug=3.17.100.v20210220-1238
@org.eclipse.jdt.launching=3.19.100.v20210217-1644
@org.eclipse.jdt.ui=3.22.100.v20210224-0730
@org.eclipse.ui.workbench=3.122.100.v20210215-1525
file_export_version=3.0


  </details>
</p>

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
> > ![image](https://github.com/happy82527/MoreSkill/assets/8146645/eff7d3cf-cc48-4cba-b43e-565a370179d2)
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
> > ![image](https://github.com/happy82527/MoreSkill/assets/8146645/a5a27a23-7c88-40be-8803-29aa0a22b2e6)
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
> > 參考資源： [Spring Boot Developer tools](https://docs.spring.io/spring-boot/docs/1.5.16.RELEASE/reference/html/using-boot-devtools.html) ![image](https://github.com/happy82527/MoreSkill/assets/8146645/535a23de-80e9-44c8-a0aa-7947a99e3919)
> >
> > </details>
> >
