Collector
1. 웹 라이브러리(js)를 통해 서버로 유저의 현재 상태 정보(현재 보고 있는 url, 시간) 보내기
2. Track 한 정보를 저장을 하는 과정

API
1. 유저가 웹 접근 Top 10를 보여주는 API (Url Path, Count)

Display
1. Url Path 별 접근 횟수를 보여주는 그래프
(ex /home 100번, /view/1 30번 ...)

Technical Set
- Spring Boot
- MySQL
 - user_history
- Display
 - Jquery 
 - React.JS or jQuery or AngularJs 
 - Google Chart : https://developers.google.com/chart/interactive/docs/gallery/barchart
 - Web MVC : https://www.google.co.kr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0ahUKEwjfuebUmqTXAhWGJJQKHdOkA6MQFggnMAA&url=https%3A%2F%2Fspring.io%2Fguides%2Fgs%2Fserving-web-content%2F&usg=AOvVaw0mpTU9FuI4ykfo19eSzpCU
