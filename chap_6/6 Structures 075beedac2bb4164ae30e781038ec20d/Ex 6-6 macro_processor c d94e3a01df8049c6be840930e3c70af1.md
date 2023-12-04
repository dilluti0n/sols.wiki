# Ex 6-6. macro_processor.c

`hashed table` 을 이용해 매개변수를 제외한 C언어의 `#define` processor 을 구현해 보자. 

- `main`
    
    ```c
    main()
    {
    	char syntax[MAXWORD];
    	int c;
    
    	while ((c = getword(syntax, MAXWORD)) != EOF)
    		if (c == '#' && preprocess() < 0)
    			return EXIT_FAILURE;
    	print_table();
    	return EXIT_SUCCESS;
    }
    ```
    

`getword` 로 `c` 의 각 `syntax` 를 읽던 중 `#` 을 만나면 `preprocess` 를 실행시킨다.

- `preprocess`
    
    ```c
    /* preprocessing unit */
    int preprocess(void)
    {
    	int err = 0;
    	char syntax[MAXWORD];
    	
    	getword(syntax, MAXWORD);
    	switch (syn_switcher_for_preprocess(syntax)) {
    	case DEFINE:
    		err = load_define_macro();
    		break;
    	case UNKNOWN:
    		fprintf(stderr, "%s: unknown prefix \"%s\".\n",__func__, syntax);
    		break;
    	}
    	return err;
    }
    ```
    

`preprocess` 에서는 `#` 다음 단어인`syntax` 를 검사하며, `syntax` 가 `define` 인 경우`load_define_macro` 를 통해 그 줄의 macro 를 `hashtab` 에 load 한다. 만일 추후에 preprocess 를 위한 다른 `syntax` (`inlucde`, `pragma` ,…) 를 추가할 예정이라면, 여기에 쉽게 추가할 수 있다.

- `load_define_macro`
    
    ```c
    /* get define macro (name, defn) from input stream and load to hashed list */
    int load_define_macro(void)
    {
    	char name[MAXWORD], defn[MAXWORD];
    	int err;
    
    	err = get_words_for_define_macro(name, defn, MAXWORD);
    	if (err >= 0 && install(name, defn) == NULL)
    		err = -1;
    	return err;
    }
    ```
    

`load_define_macro` 는 `get_words_for_define_macro` 를 통해 그 줄의 `name` 과 `defn` 을 parse 하여 얻어오고, 그것을 그대로 `hashtab` 에 `install` 한다. 

이때 `get_words_for_define_macro` 가 에러를 발생시킨다면(음수를 리턴한다면) `install` 하지 않고 음수를 리턴하며, `install` 에서 `allocation` 에러가 발생하면 `-1` 을 리턴한다.

- `get_words_for_define_macro`
    
    ```c
    int get_words_for_define_macro(char *name, char *defn, int lim)
    {
    	int c;
    	char *w;
    
    	w = name; /* get name */
    	while (isspace(c = getch()))
    		;
    	if (c != EOF)
    		*w++ = c;
    	for (; w - name < lim; w++)
    		if (isspace(*w = c = getch())) {
    			ungetch(c);
    			break;
    		}
    	if (w - name >= lim) {
    		fprintf(stderr, "%s: too long macro name\n", __func__);
    		return -1;
    	}
    	*w = '\0'; /* name */
    	w = defn; /* get defn */
    	while (isblank(c = getch()))
    		;
    	if (c != EOF)
    		*w++ = c;
    	for (; w - defn < lim; w++)
    		if ((*w = c = getch()) == '\n') {
    			ungetch(c);
    			break;
    		}
    	if (w - defn >= lim) {
    		fprintf(stderr, "%s: too long defn for name: %s\n", __func__, name);
    		return -1;
    	}
    	*w = '\0'; /* defn */
    	return 0;
    }
    ```
    

 사이가 `space` 로 구분된 `name` 과 `defn` 을 각각 load 한다. 이때 주의점은 `defn` 은 중간에 `spcae` 가 들어가도 되므로, `\n` 이 발생할 때 까지 모든 문자를 load 해야 한다. 만일 적재할 문자가 너무 길면(`MAXWORD` 이상) 에러 메세지를 발생시키고 음수를 리턴한다.

사용한 로직은 위에 다 주어져 있어 그리 어렵지 않았지만, 적절한 함수명과 범위를 정해 코드가 잘 구조화되고 잘 읽히도록 만드는 것이 어려웠다. 주어진 일을 잘 수행하도록 하는 코드를 구성하는 것은 함수명을 정하는 데에서부터 시작하는 것 같다. 혹은 막 쓰고 수정하면서 하던가…