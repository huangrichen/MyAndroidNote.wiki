Service的创建
`   @Override`
    `public void onCreate(Bundle savedInstanceState) {`
        `super.onCreate(savedInstanceState);`
        `setContentView(R.layout.main);`
        `buttonStart = (Button) findViewById(R.id.bt1);`
        `buttonStop = (Button) findViewById(R.id.bt2);`
        `buttonBind = (Button) findViewById(R.id.bt3);`
        `buttonUnbind = (Button) findViewById(R.id.bt4);`
        `buttonCount = (Button) findViewById(R.id.bt5);`
        `buttonStart.setOnClickListener(this);`
        `buttonStop.setOnClickListener(this);`
        `buttonBind.setOnClickListener(this);`
        `buttonUnbind.setOnClickListener(this);`
        `buttonCount.setOnClickListener(this);`
    `}`