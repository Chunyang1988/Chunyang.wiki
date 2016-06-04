# SQLBrite


[SQLBrite](https://github.com/square/sqlbrite)e说简单点就是通过RxJava方式写的一种数据库模式，因为数据库操作最好是不要再Android主线程操作的，因此，使用RxJava方式能够很方便的调度线程。

## 基本使用

### A.创建

        SqlBrite sqlBrite = SqlBrite.create();
        BriteDatabase db = sqlBrite.wrapDatabaseHelper(openHelper, Schedulers.io());


### B.使用

  a).insert、delete、update

  跟SQLiteDatabase.insert | SQLiteDatabase.update | BriteDatabase.delete的方式是一样使用。

        BriteDatabase.insert(@NonNull String table, @NonNull ContentValues values)

        BriteDatabase.update(@NonNull String table, @NonNull ContentValues values,
                      @Nullable String whereClause, @Nullable String... whereArgs) 

        BriteDatabase.delete(@NonNull String table, @Nullable String whereClause,
                      @Nullable String... whereArgs) 



  b). createQuery

  跟SQLiteDatabase.rawQuery类此，只是返回类型不同返回QueryObservable


       BriteDatabase.createQuery(@NonNull final String table, @NonNull String sql)

       BriteDatabase.createQuery(@NonNull final String table, @NonNull String sql,
                                       @NonNull String... args)


  PS:
  之后就是更使用RxJava方式交互


  d).事物Transaction newTransaction() 

  简单事例


    public void setCacheList(List<Cache> lists) {
        BriteDatabase.Transaction transction = dbHelper.newTransaction();
        try {
            for (Cache cache : lists) {
                ContentValues values = new ContentValues();
                cache.setContentValues(values);
                dbHelper.insert(CacheColumn.TABLE_NAME, values);
                transction.markSuccessful();
            }
        } finally {
            transction.end();
        }
    }



### C.简单使用

    public void addCache(String json, int type) {
        Cache cache = new Cache();
        cache.setType(type);
        cache.setJson(json);
        final ContentValues cv = new ContentValues();
        cache.setContentValues(cv);
        StringBuilder sb = new StringBuilder();
        sb.append("select ").append(CacheColumn.JSON).append(" from ").append(CacheColumn.TABLE_NAME);
        Observable<SqlBrite.Query> query = dbHelper.createQuery(CacheColumn.TABLE_NAME, sb.toString());
        query.map(new HaveDataFunc()).subscribe(new Action1<Boolean>() {
            @Override
            public void call(Boolean aBoolean) {
                if (aBoolean)
                    dbHelper.update(CacheColumn.TABLE_NAME, cv, CacheColumn.TYPE + " =?", "1");
                else
                    dbHelper.insert(CacheColumn.TABLE_NAME, cv);

                dbHelper.update(CacheColumn.TABLE_NAME, cv, CacheColumn.TYPE + " =?", "1");
            }
        });
    }




    static class HaveDataFunc implements Func1<SqlBrite.Query, Boolean> {

        @Override
        public Boolean call(SqlBrite.Query query) {
            Cursor cursor = query.run();
            return cursor != null && cursor.moveToNext();
        }
    }




    public void getCache(int type, Subscriber<List<Cache>> subscriber) {
        Observable<SqlBrite.Query> query = dbHelper.createQuery(CacheColumn.TABLE_NAME, "select * from " + CacheColumn.TABLE_NAME);
        query.map(new Func1<SqlBrite.Query, List<Cache>>() {
            @Override
            public List<Cache> call(SqlBrite.Query query) {
                List<Cache> list = null;
                Cursor cursor = query.run();
                if (cursor != null) {
                    list = new ArrayList<Cache>();
                    while (cursor.moveToNext()) {
                        Cache r = new Cache();
                        r.setDataFromCursor(cursor);
                        list.add(r);
                    }
                }
                return list;
            }
        }).observeOn(AndroidSchedulers.mainThread()).subscribe(subscriber);
    }



