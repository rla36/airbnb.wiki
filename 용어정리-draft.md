# 홈 화면 
API 따로

```json
{
  "title": "가까운 여행지 둘러보기",
  "contents":[
      {
      "location":"서울",
      "imageURL":"~~.jpg"
      "type":"차",
      "time":30, (분 단위?)
        },
          {
      "location":"경주",
      "imageURL":"~~.jpg"
      "type":"차",
      "time":75, (분 단위?)
        },
    ]
}
```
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
## Request
```json
{
    "checkIn": 20210517,
    "checkOut": ,
    "priceRange": {
        "minPrice": 
        "maxPrice":
    },
    "guest":{
        "adult": 2, 
        "child": 2,
        "infant": 1
    }
}
```
## 숙소 정보
```json
{
    "stayCount":300
    "stays":
        [
        {
        "id": 3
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
        "totalPrice": 82953,
        "rating": 4.8,
        "reviewCount": 127,
        "coordinate": 
        }
        ]
}
```
### 예약하기 모달
- request: id 보내기
- 
- 4% 주 단위요금은 전체 요금\*4%
```json
{
    "cleaningFee": 25996,
    "serviceFee": 182468,
    "occupancyTaxesAndFee": 18247
}
```
### 모달 POST
```json
{
    "id": 숙소 아이디
    "checkIn": 20210517,
    "checkOut": ,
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
    "imageURL",
    "title"
    "rating": 4.8,
    "reviewCount": 127,
    "location": 
    "host": {
        "name":
        "imageURL"
    },
    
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
