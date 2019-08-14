```
        //集合创建：
        Map<String, Map<String, String>> map = Maps.newHashMap();
        List<List<Map<String, String>>> list = Lists.newArrayList();

        //集合初始化：
        Set<String> set = Sets.newHashSet("one","two","three");
        List<String> lists = Lists.newArrayList("a","b","c");

        //Splitter用来分割字符串
        String s = " adsf, sd,    fa ,,fa, sd, fasld,fa ";
        Splitter splitter = Splitter.on(",").omitEmptyStrings().trimResults();
        System.out.println(splitter.split(s).toString());//[adsf, sd, fa, fa, sd, fasld, fa]
        //Splitter 通过正则表达式分割字符串
        Splitter.onPattern("\\s+").split("1 \t   2 3");//[1,2,3]

        //拼接
        String value = Joiner.on("-").skipNulls().join(lists);//跳过null值
        System.out.println(value);//a-b-c

        //表明你想匹配的一个确定的字符。
        boolean b = CharMatcher.is('a').matchesAllOf("aaa");//true
        System.out.println(b);

        int count = CharMatcher.is('b').countIn("ababa");//总共出现的次数 2
        int i = CharMatcher.is('b').indexIn("ababa");//第一次出现目标字符的位置 1
        int in = CharMatcher.is('b').lastIndexIn("ababa");//最后一次出现目标字符的位置 3
        String s1 = CharMatcher.anyOf("ab").removeFrom("ababac");//移除指定字符串c
```