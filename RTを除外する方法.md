## 概要
RTを除外する方法は、検索クエリに「 -filter:retweets」を含める必要があります。  
しかし、本GASスクリプトでは、上記の表記のままでは使用できません。  
使用する際には、URLに使用できるように以下の形に変換します。
```
%20-filter%3Aretweets
```
%20 はスペース、%3A はコロンです

これを検索ワードの後ろにくっつけます。  
たとえば、あるアカウントの「#原神」というツイートのリツリート除外したければ、serchTweetに入る文は次のようになります。
```
serchTweet = "%23原神%20-filter%3Aretweets"
```

## HashtagTweetToDiscord.gs に適用する例
対象ソースはrev-[125056c](https://github.com/KanoeGitHub/HashtagTweetToDiscord/commit/125056c35a60639f526efc6422841502fd64ca40)を想定しています。
### 例1: getMyHashTweets 関数で使用する場合
json変数に格納する内容を以下のコードに変更します。
```
var json = service.fetch('https://api.twitter.com/1.1/search/tweets.json?q=from%3A'+screenName+'%20'+serchString+'%20-filter%3Aretweets'+'&count='+count+ { 'headers': bearer_auth_header });
```

### 例2: アカウント毎で管理する場合
アカウント毎の関数で指定する場合（こちらの方が、使い勝手がいいと思う）  
104行目を以下の様に変更します。（例としてアカウントネームを@Genshin_7、検索ハッシュタグを#原神にしています。）
```
getMyHashTweets("@Genshin_7", "%23原神%20-filter%3Aretweets", 10, webhook );
```