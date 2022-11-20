
### REFERENCES
* ref0: 标注工具大全 https://github.com/doccano/awesome-annotation-tools
* ref1: https://zhuanlan.zhihu.com/p/129302829
* ref2: http://shihanmax.top/2021/10/03/%E5%AE%9E%E4%BD%93-%E5%85%B3%E7%B3%BB%E6%A0%87%E6%B3%A8%E5%B7%A5%E5%85%B7brat%E7%9A%84%E4%BD%BF%E7%94%A8/
* ref3: https://anxiang1836.gitbook.io/nlp-keypoints/05-info-extraction/04-brat


### ATTENTIONS
#### 关于中文的不支持的设置
/server/src/projectconfig.py 大约200行左右，将正则表达式替换为如下方式
```
n = re.sub(u'[^a-zA-Z\u4e00-\u9fa5<>,0-9_-]', '_', n)
```
#### 预标注格式处理
为每个.txt文件配一个前缀相同的.ann文件
.ann文件内部每一行的格式
```
TD{entity_indx}\t{entity_type}\s{indx_st}\s{indx_ed}\t{entity_txt}
```
#### brat核心配置文件框架生成
```
def gen_brat_conf(tgt_dir):
    """生成brat的核心配置"""
    import os
    visual_conf = os.path.join(tgt_dir, 'visual.conf')
    anno_conf = os.path.join(tgt_dir, 'annotation.conf')
    tool_conf = os.path.join(tgt_dir, 'tools.conf')
    with open(visual_conf, 'w') as fo:
        keys = ['[labels]', '[drawing]', '[options]']
        fo.write('\n\n'.join(keys))
    
    with open(anno_conf, 'w') as fo:
        keys = ['[entities]', '[relations]', '[events]', '[attributes]']
        fo.write('\n\n'.join(keys))
        
    with open(tool_conf, 'w') as fo:
        keys = ['[options]', '[search]', '[annotators]', '[disambiguators]', '[normalization]']
        fo.write('\n\n'.join(keys))
```

下面阐述每个配置文件的基本样式
● annotation.conf
对于仅实体类型的标注工作，只需要在[entities]下进行内容填写，如：
![image](https://user-images.githubusercontent.com/23775636/202910122-f5dafa5d-2de0-4bda-9b41-ce3eb230612d.png)

● visual.conf
对于visual.conf，基本操作下只需要配置[drawing]下进行内容填写，每种实体类型color_code可由CommonCodes项目中的labels2col_codes函数进行生成
![image](https://user-images.githubusercontent.com/23775636/202910142-b87415b5-289c-43de-be79-9beadf0f2e48.png)


● tool.conf
一般情况下采用默认配置即可，高级需求再行研究

随机生成颜色code
借助seaborn可生成间隔较为一致的颜色系列
```
def labels2col_codes(labels):
    def rgb_to_hex(rgb_triplet) -> str:
        """
        ref: python package `webcolors`
        Convert a 3-tuple of integers, suitable for use in an ``rgb()``
        color triplet, to a normalized hexadecimal value for that color.
        """
        rgb_triplet = (0 if value < 0 else 255 if value > 255 else value for value in rgb_triplet)
        return "#{:02x}{:02x}{:02x}".format(*rgb_triplet)
    import random
    import seaborn as sns
    length = len(labels)
    col_tuples = sns.color_palette('Paired', length)
    codes = []
    labels2codes = {}
    for tup in col_tuples:
        tup_ = [int(x*255.0) for x in tup]
        code = rgb_to_hex(tup_)
        codes.append(code)
    random.shuffle(codes)
    for lab, code in zip(labels, codes):
        labels2codes[lab] = code
    return labels2codes
```