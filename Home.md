1. json解析数组
`List<onLineSong> song = gson.fromjson(jsonstirng, new TypeToken<List<onLineSong>>)`
1. json不用一次性解析
JsonElement
2、select _id,datetime(date_added,'unixepoch','localtime'),_data,parent from files where _data like '%/storage/emulated/0/Android/obb%' order by parent desc
