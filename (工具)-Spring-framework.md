[[_TOC_]]

# Spring Framework

[Reference Document](https://docs.spring.io/spring-framework/docs/3.0.x/spring-framework-reference/html/)

# @Transactional

<p>
  <details>
    <summary>交易失敗回滾機制</summary>
    <ul>
      <li>
         Ref. [Spring AOP proxy代理](https://matthung0807.blogspot.com/2020/10/spring-call-same-class-transactional-method-no-rollback.html#:~:text=Spring%20AOP%E7%9A%84proxy%E4%BB%A3%E7%90%86)
      </li>
      <li>
          Ref. (<strong>重點總結</strong>) [註解的限制(結論)](https://www.twblogs.net/a/5d025804bd9eee487be97020#:~:text=%E7%B5%90%E8%AB%96)
      </li>
   </ul>
  
![image](uploads/965de2a743e87e060ee6c6275f60222d/image.png)
  </details>
</p>

# @SpringBootApplication、@Configuration、@Bean、@Conditional
<p>
  <details>
     <summary>@SpringBootApplication本身包含@Configuration</summary>
  Ref. [@Configuration作用](https://matthung0807.blogspot.com/2019/04/spring-configuration_28.html#:~:text=@SpringBootApplication%E9%A1%9E%E6%9C%AC%E8%BA%AB)
![image](uploads/dd2551dbac17ff03478fe29a2b33d2bd/image.png)
![image](uploads/c70ab6cabc6c5522ccd47d0fac5b0a6e/image.png)
![image](uploads/99f57bb5910de40b08ebcc0e65f5e52e/image.png)
![image](uploads/1fb7f0c1a78fdae3e760a9af09fbbba8/image.png)
   </details>
</p