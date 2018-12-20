Additionally, you want to draw things on element in animation.

## Download Sample File
You can download a sample file from [SVGA-Samples](https://github.com/yyued/SVGA-Samples/blob/master/kingset.svga?raw=true) to try.

## Step

### Load animation as usual.

```objectivec
// Setup a SVGAPlayer by yourself.
SVGAParser *parser = [[SVGAParser alloc] init];
[parser parseWithURL:[NSURL URLWithString:@"https://github.com/yyued/SVGA-Samples/blob/master/posche.svga?raw=true"] completionBlock:^(SVGAVideoEntity * _Nullable videoItem) {
    
} failureBlock:nil];
```

### Setup drawer.

```objectivec
[...aPlayer setDrawingBlock:^(CALayer *contentLayer, NSInteger frameIndex) {
    // do things by yourself
} forKey:@"banner"];
```

## ImageKey

The `imageKey` is the name of png file, ask your designer tell you the file name.

For example, the layer png image file name is `xxx.png`, `imageKey` is `xxx`. File name should always use English name, do not use Chinese or Japanese etc.