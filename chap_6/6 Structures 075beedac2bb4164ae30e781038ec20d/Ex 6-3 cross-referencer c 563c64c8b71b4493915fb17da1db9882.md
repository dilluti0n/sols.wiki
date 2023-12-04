# Ex 6-3. cross-referencer.c

입력한 텍스트의 `linking_words` 를 제외한 모든 단어를 사용된 줄 번호를 포함해 알파벳순으로 출력한다. 각 단어는 위와 동일한 순서로 이진 트리에 저장되며 각 단어가 사용된 줄 번호는 트리의 각 `node->list_head` 가 가리키는 linked list 에 저장된다. 

- `linked lists in a tree`
    
    ```c
    struct tree_node {
    	char *word;
    	struct list_node *list_head; /* 줄 번호 list */
    	struct tree_node *left;
    	struct tree_node *right;
    };
    struct list_node {
    	int line;
    	struct list_node *next;
    }
    ```
    
- `getword`
    
    ```c
    int getword(char *word, int lim)
    {
    	static int line = 1;
    	/* ... */
    	while (isspace(c = getch()))
    		if (c == '\n')
    			line++;
    	if (c == EOF)
    		return c;
    	/* ... */
    	return line;
    }
    ```
    

각 단어가 사용된 줄 번호를 입력받기 위해 `static int line;` 을 사용하여 단어를 가져올때 그 단어의 줄 번호를 반환하도록 `getword` 를 수정했다.

- `main`
    
    ```c
    main()
    {
    	char word[MAXWORD];
    	int line;
    	struct tree_node *root = NULL;
    
    	while ((line = getword(word, MAXWORD)) != EOF)
    		if (isalpha(word[0]) && !islinkingword(word))
    			root = addtree(root, word, line);
    	tree_print(root);
    
    	exit(EXIT_SUCCESS);
    }
    ```
    

`islinkingword` 는 `binsearch` 를 통해 입력받은 `word` 가 `linking_words[]` 에 있는지 아닌지 살피며 있으면 `1`, 없으면 `0` 을 반환하며, 이를 통해 `linking_words` 에 존재하지 않는 `word` 만 `addtree` 로 전달하여 이진 트리에 `load` 한다.

- `addtree`
    
    ```c
    struct tree_node* addtree(struct tree_node* p, char* w, int line)
    {
    	int cond;
    
    	if (p == NULL) {
    		p = (struct tree_node *) malloc(sizeof (struct tree_node));
    		p->word = strdup(w);
    		p->list_head = addlist(p->list_head, line);
    		p->left = NULL;
    		p->right = NULL;
    	} else if ((cond = strcmp(w, p->word)) == 0) {
    		p->list_head = addlist(p->list_head, line);
    	} else if (cond < 0) {
    		p->left = addtree(p->left, w, line);
    	} else {
    		p->right = addtree(p->right, w, line);
    	}
    	return p;
    }
    ```
    
    `addtree` 는 트리를 탐색하며 새로운 단어나 똑같은 단어를 마주했을 때 `addlist` 를 통해 노드에 줄 번호를 저장하며 `word` 를 알파벳순으로 `load` 하는 방법은 위와 동일하다.
    
- `addlist`
    
    ```c
    struct list_node* addlist(struct list_node* p, int line)
    {
    	if (p == NULL) {
    		p = (struct list_node *) malloc(sizeof (struct list_node));
    		p->line = line;
    		p->next = NULL;
    	} else {
    		p->next = addlist(p->next, line);
    	}
    	return p;
    }
    ```
    
    `addlist` 는 호출될 때마다 재귀적으로 `list` 의 `tail` 을 탐색하여 `line` 을 데이터로 가지는 새로운 노드를 덧붙힌다.
    

`tree_print` 는 위와 동일한 방식으로 저장된 단어를 알파벳순으로 출력하지만, 출력 시 `list_print` 를 사용해 각 노드가 가리키는 linked list 또한 출력한다.

- `tree_print`
    
    ```c
    void tree_print(struct tree_node *p)
    {
    	if (p != NULL) {
    		tree_print(p->left);
    		printf("%s: ", p->word);
    		list_print(p->list_head);
    		tree_print(p->right);
    	}
    }
    ```
    
- `list_print`
    
    ```c
    void list_print(struct list_node *p)
    {
    	if (p != NULL && p->next == NULL) {
    		printf("%d", p->line);
    		list_print(p->next);
    	} else if (p != NULL) {
    		printf("%d, ", p->line);
    		list_print(p->next);
    	} else {
    		putchar('\n');
    	}
    }
    ```
    

각 단어의 줄번호가 몇개 저장될지 `getword` 가 문서의 끝까지 읽을 때까지 알 수 없기 때문에, 이진 트리의 각 노드에 하위 array 보다 하위 linked list 를 사용하여 저장하는 것이 효율적이며 적합하다.