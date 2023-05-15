# Table of Contents

- [`markdown-toc` - Generate your Table of Contents](#`markdown-toc`---generate-your-table-of-contents)

  - [編譯規約](#編譯規約)
    
    - [概述](#概述)
    
    - [通則](#通則)
    
      - [命名風格](#命名風格)
    
      - [集合處理](#集合處理)

# 編譯規約

## 概述

希望提高開發效率，縮短開發週期，鑑於每位工程師學經歷，應用於書寫習慣上有所差異。\
為求便於閱讀自己或他人工程師代碼的理解，最好使用共同的常用命名方法，\
這樣能減少維護差異性，從而快速加入專案運維處理。

以下內容將列出總結摘要

Ref. [阿里巴巴Java開發手冊(終極版)pdf](https://github.com/xongEr/Book/blob/master/%E9%98%BF%E9%87%8C%E5%B7%B4%E5%B7%B4Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%EF%BC%88%E7%BB%88%E6%9E%81%E7%89%88%EF%BC%89.pdf)、 [p3c/Java開發手冊(黃山版)pdf](https://github.com/alibaba/p3c/blob/master/Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C(%E9%BB%84%E5%B1%B1%E7%89%88).pdf)、 [方法命名規範 - 博客](https://blog.csdn.net/weixin_42515089/article/details/114045454?utm_medium=distribute.pc_relevant.none-task-blog-2\~default\~baidujs_baidulandingword\~default-0-114045454-blog-119951515.pc_relevant_multi_platform_whitelistv2_exp180w&spm=1001.2101.3001.4242.1&utm_relevant_index=3)、 [方法命名規範 - 博客](https://blog.csdn.net/fuhanghang/article/details/119951515)

## 通則

### 命名風格

<details>
<summary>駝峰命名法</summary>

> 指混合使用大小寫`自然單詞`來組建成變數和函數的命名方式，`首字母必須小寫` \
> 杜絕命名名稱中夾帶不在規範內的縮寫，避免不知其意義 \
> 市面上仍有其他命名工具，但都必須遵循：`命名準確, 不爭議且長度適中`
>
> Ref. [幾種常見的程序命名方法(規則)](https://blog.csdn.net/weixin_39640298/article/details/84309402?spm=1001.2101.3001.6650.2&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7Edefault-2-84309402-blog-119951515.pc_relevant_multi_platform_whitelistv2_exp180w&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7Edefault-2-84309402-blog-119951515.pc_relevant_multi_platform_whitelistv2_exp180w&utm_relevant_index=5)
>
> ```
> 變數
> int customerListPageSize = 0;
> 
> 方法
> void printMarketingSaleProductsStatasticsPdf();
> 
> 類別
> public class CrmCustomer()
> ```

</details>

<details>
<summary>何謂方法</summary>

> - 命名規則首字母小寫，符合 '小'駝峰命名規則
> - 語句集合，一起執行1個功能，視為功能(單元)模組
> - 解決一類問題的步驟之有序組合
> - 可包含於類別或實體對象中
> - 在程序中被創建，最好保持方法的原子特性，在其他地方被引用
> - 方法的設計原則：`一個方法只完成1個功能，利於後期擴展商業邏輯`

</details>

<details>
<summary>規範 用法/範例</summary>

```
所有變數、方法、類別都要知名見義
  - Package：
     - 字組都應為小寫，並以DOT(.)來分隔僅一個單數形式的英語單詞(自然單詞)
     - 規則參考spring框架結構
     - 第一字組：公認網域名之一，常見小寫ASCII字串，例如 com、edu、gov、mil、net、org等
     - 第二字組：專案名稱
     - 第三字組：領域
     - 第四字組：功能用途，例如 utility(實用工具)、controller(控制)、service(服務接口)、common(通用)等
     - 第五字組：實作或序列類別物件，例如bo(參數物件)、impl(服務接口實作/商業邏輯)，或與第四字組相關等
  例：
    com.kakarote.jxc.service
    com.kakarote.jxc.service.impl
    com.kakarote.jxc.entity.po
    com.kakarote.jxc.common.enum
    ...

  - 首字母大寫(UpperCamelCase風格)
    - Class(類別)
      - 例如 從遠端倉庫拉取代碼的類別命名，PullCodeFromRemoteRepository

    - 特例命名
      - 首字命名，例如 (抽象類別) Abstract或Base開頭
      - 結尾命名
        - 例如 (領域模型的相關) PO / BO / VO / Exception / Service / Impl / Enum 等結尾
        - 例如 (設計模式) Factory / Proxy / Observer 等結尾

  - 首字母小寫(lowerCamelCase風格)
    - 屬性(成員變數、方法、對象變數、所有標示：
  
  - 常數變量，全部大寫，自然單詞用下底線(under line)隔開

  - 方法、屬性
    - Service/DAO 層級
      - 獲取單個對象，get做前綴
      - 獲取多個對象，list做前綴
      - 獲取統計值，count做前綴
      - 插入，save做前綴
      - 刪除，remove做前綴
      - 修改，update做前綴
      - 驗證，check/verify做前綴
```

</details>

### 集合處理

<details>
<summary>規範 用法/範例</summary>

```
  - 集合轉數組，使用集合toArray(T[] array)傳入一樣的數組，大小就是list.size()

  List<String> list = new ArrayList<String>(2);
  list.add("guan");
  list.add("bao");
  String[] array = new String[list.size()];
  array = list.toArray(array);

  - 集合初始化，指定集合初始值大小
  
  HashMap用(int initialCapacity)初始化，
  initialCapacity = (需要存儲的元素個數 / 負載因子) + 1
  
  其中 負載因子默認0.75，無法確定初始值大小，請務必設定為16。
  HashMap<String, Object> customerInformation = new HashMap<String, Object>(16);
```

</details>

