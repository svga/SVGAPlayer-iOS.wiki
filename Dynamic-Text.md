You may add text above an element just like this.

![](https://github.com/PonyCui/resources/blob/master/svga_replace_text.gif?raw=true)

## Download Sample File
You can download a sample file from [SVGA-Samples](https://github.com/yyued/SVGA-Samples/blob/master/kingset.svga?raw=true) to try.

## Step

### Load animation as usual

```objectivec
// Setup a SVGAPlayer by yourself.
SVGAParser *parser = [[SVGAParser alloc] init];
[parser parseWithURL:[NSURL URLWithString:@"https://github.com/yyued/SVGA-Samples/blob/master/posche.svga?raw=true"] completionBlock:^(SVGAVideoEntity * _Nullable videoItem) {
    
} failureBlock:nil];
```

### Setup text

```objectivec
NSAttributedString *text = [[NSAttributedString alloc] initWithString:@"Pony send Kitty flowers."
                                                            attributes:@{
                                                                        NSForegroundColorAttributeName: [UIColor whiteColor],
                                                                        NSFontAttributeName: [UIFont boldSystemFontOfSize:28.0],
                                                                        }];
[...aPlayer setAttributedText:text forKey:@"banner"];
```

## ImageKey

The `imageKey` is the name of png file, ask your designer tell you the file name.

For example, the layer png image file name is `xxx.png`, `imageKey` is `xxx`. File name should always use English name, do not use Chinese or Japanese etc.