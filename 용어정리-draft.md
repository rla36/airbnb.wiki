# 홈 화면 
## 가까운 여행지 둘러보기 탭 (+iOS 근처의 인기 여행지)
- time 단위는 분으로 한다.
```json
{
  "title": "가까운 여행지 둘러보기",
  "contents":[
      {
      "location": "서울",
      "imageURL": "~~.jpg",
      "type": "차",
      "time":30, 
      },
      {
      "location": "경주",
      "imageURL": "~~.jpg",
      "type": "차",
      "time":75,
       },
    ]
}
```
### 어디서나, 여행은 살아보는 거야 탭
```json
{
    "title":"어디서나, 여행은 살아보는 거야",
    "contents":[
        {
        "imageURL":"~",
        "themeTitle"
        },
        {
        "imageURL":"~",
        "themeTitle"
        }
        ]
}
```
# 숙소 검색
## Request
```json
{
    "checkIn": 20210517,
    "checkOut": 20210520,
    "priceRange": {
        "minPrice": 100000,
        "maxPrice": 200000
    },
    "guest":{
        "adult": 2, 
        "child": 2,
        "infant": 1
    }
}
```
## 숙소 정보
- coordinate:는 지도상 좌표 정보이다.
```json
{
    "stayCount":300,
    "stays":
        [
        {
        "id": 3,
        "location":"서초구",
        "category":"아파트",
        "title":"spacious 어쩌고",
        "option":{
            "maxGuestCount":3,
            "roomType":"원룸",
            "bedCount": 1,
            "bathroomCount": 1
        },
        "amenities": [
            "주방", "무선인터넷","에어컨"
        ],
        "pricePerNight": 82953,
        "rating": 4.8,
        "reviewCount": 127,
        "coordinate": 
        }
        ]
}
```
### 예약하기 모달
- request: id 보내기
- 4% 주 단위요금은 FE, iOS에서 전체 요금\*4%로 계산한다.
```json
{
    "cleaningFee": 25996,
    "serviceFee": 182468,
    "occupancyTaxesAndFee": 18247
}
```
### 모달 POST
- id는 숙소 id.
```json
{
    "id": 3,
    "checkIn": 20210517,
    "checkOut": 20210520,
    "guest":{
        "adult": 2, 
        "child": 2,
        "infant": 1
    }
}
```
# IOS
## 상세보기 
```json
{
    "imageURL": "숙소사진URL",
    "title": "spacious and comfortable cozy house #4",
    "rating": 4.8,
    "reviewCount": 127,
    "location": "서초구 서울",
    "host": {
        "name": "Jong",
        "imageURL": "Jong 프사 URL"
    },
    "option":{
            "maxGuestCount":3,
            "roomType":"원룸",
            "bedCount": 1,
            "bathroomCount": 1
    },
    "description": "강남역 5번 출구에서 ~",    
}
```

"description"

## 위시리스트
- 하트 누르면 post 요청

user-> wishlist넣기.

## 예약리스트
- 목록 보기
{

}
- 상세 보기
```json
{
    "imageURL": " ~",
    "location": "서초구 서울",
    "title": ""
}
```
