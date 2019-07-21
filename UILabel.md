# UILabel


### [字体大全](http://www.2cto.com/kf/201306/217730.html)

### 导入第三方字体
- 往工程导入字体文件
- **info.plist** -> 添加 **Array "Fonts provided by application"** -> **Array** 中添加 **Item** "字体文件名.带后缀"
- **Target** -> **Bulid Phases** -> **Copy Bundle Resources** 确认是否有相应字体

### 计算字体大小

```objective-c
CGSize textSize = [nameStr sizeWithAttributes:@{NSFontAttributeName: [UIFont systemFontOfSize:16.0]}];

// 会固定label宽度，然后高度根据文字多少增加。此处固定宽度是label的width=100
[label sizeToFit];
```

### 显示 HTML
```objective-c
NSAttributedString *attrStr = [[NSAttributedString alloc] initWithData:[htmlString dataUsingEncoding:NSUnicodeStringEncoding] options:@{ NSDocumentTypeDocumentAttribute: NSHTMLTextDocumentType } documentAttributes:nil error:nil];
label.attributedText = attrStr;  
```

### 字体格式

```objective-c
UILabel *label = [[UILabel alloc] initWithFrame:CGRectMake(10, 70, 300, 200)];
label.numberOfLines = 0;
label.backgroundColor = [UIColor colorWithRed:235/255.0 green:235/255.0 blue:235/255.0 alpha:1];
NSMutableAttributedString *text = [[NSMutableAttributedString alloc] initWithString:@"1321313123211273127318273819273817381738713712837173812731837128371297319737131719371273187328193721731793n"];
//设置字体颜色
[text addAttribute:NSForegroundColorAttributeName value:[UIColor redColor] range:NSMakeRange(0, text.length)];

//设置缩进、行距
NSMutableParagraphStyle *style = [[NSMutableParagraphStyle alloc] init];
style.headIndent = 30;//缩进
style.firstLineHeadIndent = 0;
style.lineSpacing = 10;//行距
[text addAttribute:NSParagraphStyleAttributeName value:style range:NSMakeRange(0, text.length)];
```

### 字体颜色
enable = NO 会使 textColor 设置失效，且文本颜色为灰色
