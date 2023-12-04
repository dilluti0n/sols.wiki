# 6: Structures

[](https://github.com/dilluti0n/sols/tree/master/6)

solution for chap 6 exercises (1~6)

- `getword` : get next word or char from input
    - `int getword(char *word, int lim)`
        
        ```c
        int getword(char *word, int lim)
        {
        	int c, getch();
        	void ungetch();
        
        	while (isspace(c = getch()))
        		;
        	if (c != EOF)
        		*w++ = c;
        	if (!isalpha(c)) {
        		*w = '\0';
        		return c;
        	}
        	for (; --lim > 0; w++)
        		if (isalnum(*w = getch())) {
        			ungetch();
        			break;
        		}
        	*w = '\0';
        	return word[0];
        }
        ```
        
    
    input 의 각 단어를 space, 특수문자, 숫자로 구분하여 토큰화한다. 함수를 호출할 때마다 다음 토큰이 호출되며, input stream 이 마지막 토큰의 다음 글자로 넘겨진다. 각 
    
    - 특수문자
    - 알파벳으로 시작하지 않는 숫자
    - 알파벳으로 시작하는 연속된 알파벳 또는 숫자의 문자열
    
    은 하나의 토큰으로 취급된다. `Ex 6-1` 에서는 c언어에 적용하기 위해 `_` 로 시작하거나 중간에 `_` 가 있는 경우를 한 토큰으로 취급하고, `space` 를 skip 하는 앞 부분에 `literal`, `comment`, `preprocessor` 를 각각 구분해서 skip 하는 알고리즘을 추가해 주면 된다.
    

[Ex 6-1. `word_count.c`](6%20Structures%20075beedac2bb4164ae30e781038ec20d/Ex%206-1%20word_count%20c%20ce9e8d2c3d6d4cd29aa108c9514a7487.md)

세야 하는 단어의 목록이 주어진 경우에는 위처럼 `array` 와 `binsearch` 를 사용해 효율적으로 단어를 셀 수 있지만, 그것이 주어지지 않은 경우에는 선형적으로 `array`에 대입해야 해 비효율적이며 적합하지 않다. `binary tree` 를 통해 효율적으로 단어를 세고, 알파벳 순으로 정렬하여 출력할 수 있다.

- `binary tree`
    
    ```c
    #include <stdio.h>
    #include <string.h>
    #include <stdlib.h>
    
    struct tnode {
    	char *word;
    	int count;
    	struct tnode *left;
    	struct tnode *right;
    };
    
    struct tnode *addtree(struct tnode *, char *);
    
    main()
    {
    	struct tnode *root = NULL;
    	/* ... */
    	while (getword(word, MAXWORD) != EOF)
    		root = addtree(root, word);
    	/* ... */
    	return 0;
    }
    
    struct tnode *addtree(struct tnode *p, char *w)
    {
    	int cond;
    
    	if (p == NULL) {
    		p = (struct tnode *) malloc(sizeof (struct tnode));
    		p->word = strdup(w);
    		p->count = 1;
    		p->left = p ->right = NULL;
    	} else if (!(cond = strcmp(p->word , w)) {
    		p->count++;
    	} else if (cond > 0) {
    		p->left = addtree(p->left, w);
    	} else {
    		p->right = addtree(p->right, w);
    	}
    	return p;
    }
    ```
    
- `treeprint`
    
    ```c
    void treeprint(struct tnode *p)
    {
    	if (p != NULL) {
    		treeprint(p->left);
    		printf("%s %d\n", p->word, p->count);
    		treeprint(p->right);
    	}
    }
    ```
    

`addtree` 는 재귀적으로 트리를 탐색하여 트리의 끝 부분에 노드를 추가하거나, 그 단어가 이미 트리에 있을 경우 `p->count`를 증가시켜 단어를 센다. 입력 `w` 를 각 노드에 저장된 단어 `p->word` 와 비교해 작을 경우에는 왼쪽 노드, 클 경우에는 오른쪽 노드로 탐색해 간다. `treeprint` 를 통해 각 노드를 알파벳 순으로 출력할 수 있다.

[Ex 6-2. `group.c` ](6%20Structures%20075beedac2bb4164ae30e781038ec20d/Ex%206-2%20group%20c%20576b9e4b830d4e1b804328ec25aa710a.md)

[Ex 6-3. `cross-referencer.c`](6%20Structures%20075beedac2bb4164ae30e781038ec20d/Ex%206-3%20cross-referencer%20c%20563c64c8b71b4493915fb17da1db9882.md)

[Ex 6-4. `frequency.c`](6%20Structures%20075beedac2bb4164ae30e781038ec20d/Ex%206-4%20frequency%20c%2035a1510b68744d3db31c874f302a8220.md)

C 컴파일러는 `#define name defn` 과 같은 preprocessor macro 를 다룰 때, `name` 과 `defn` 을 `table` 에 등록시켜 놓고, 파일을 읽는 와중에 계속해서 `word` 를 `lookup` 하여 해당 `name` 이 `table` 에 존재할 때 이를 `defn` 로 대치시킨다. 이는 위의 `array` 나 `linked list` , `binary tree` 로도 구현할 수 있으나, 매 `word` 를 읽을 때마다 `lookup` 해야 하므로 그렇게 구현하면 컴파일러가 매우 매우 느려질 것이다. 

빠른 `lookup` 을 위해 `hashed table` 을 사용한다.

- `hashed table`
    
    ```c
    #define HASHSIZE 101
    
    struct nlist {
    	char *name;
    	char *defn;
    	struct nlist *next;
    }; /* node of linked list of each hashed array element */
    
    struct nlist *hashtab[HASHSIZE]; /* 
                                      * each elements of hashed
                                      * table points the head  
                                      * of each linked list.
                                      */
    ```
    
- `hash` function
    
    ```c
    /* hash: form hash for string s */
    unsigned hash(char *s)
    {
    	unsigned hashval;
    
    	for (hashval = 0; *s != '\0'; s++)
    		hashval = *s + 31 * hashval;
    	return hashval % HASHSIZE;
    }
    ```
    

즉, 특정 길이의 `array` , `hashtab[HASHSIZE]` 을 선언하고, `word` 를  `HASHSIZE`이하의 `hashval` 로 바꾸어 `hashtab[hashval]` 위치에 저장하는 것이다. 

- `install`
    
    ```c
    /* install: put (name, defn) in hashtab */
    struct nlist *install(char *name, char *defn)
    {
    	struct nlist *np;
    	unsigned hashval;
    
    	if ((np = lookup(name)) == NULL) { /* not found */
    		np = (struct nlist *) malloc(sizeof (*np));
    		if (np == NULL || (np->name = strdup(name)) == NULL)
    			return NULL;
    		hashval = hash(name);
    		np->next = hashtab[hashval];
    		hashtab[hashval] = np; /* insert np to head of list */
    	} else { /* found */
    		free((void *) np->defn); /* free previous defn */
    	}
    	if ((np->defn = strdup(defn)) == NULL)
    		return NULL;
    	return np;
    }
    ```
    

당연히 다른 단어라도 같은 `hash` 를 가지는 경우가 존재하니, `array` 의 구성요소는 `linked list` 의 `head` 를 가리키는 포인터로 하여 같은 `hash` 를 가지는 다른 단어의 경우 그 `hash` 의 `linked list` 에 추가되도록 하자.

- `lookup`
    
    ```c
    /* lookup: look for s in hashtab */
    struct nlist *lookup(char *s)
    {
    	struct nlist *np;
    
    	for (np = hashtab[hash(s)]; np != NULL; np = np->next)
    		if (!strcmp(s, np->name))
    			return np; /* found */
    	return NULL; /* not found */
    }
    ```
    

`hashed table` 을 사용하면 추가적인 메모리가 필요하고 `binary tree` 를 사용했을 때처럼 정렬은 불가능하지만, `lookup` 속도를 효과적으로 줄일 수 있다.

[Ex 6-5. `undef.c`](6%20Structures%20075beedac2bb4164ae30e781038ec20d/Ex%206-5%20undef%20c%20cd6f033b27794a299c92bc94082e0fdb.md)

[Ex 6-6. `macro_processor.c` ](6%20Structures%20075beedac2bb4164ae30e781038ec20d/Ex%206-6%20macro_processor%20c%20d94e3a01df8049c6be840930e3c70af1.md)