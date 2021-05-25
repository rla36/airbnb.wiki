## 홈 화면  

### 가까운 여행지 둘러보기 탭  
![image](https://user-images.githubusercontent.com/74045466/119428829-97fa7280-bd48-11eb-8001-58b46d8038c6.png)
- method: get
- url: /api/closeAttractions
- response:
```json
{
    "title": "가까운 여행지 둘러보기",
    "closeAttractions": [
        {
            "id": 1,
            "imageURL": "image.jpg",
            "location": "서울",
            "type": "차",
            "time": 30
        },
        {
            "id": 2,
            "imageURL": "daeguImage.jpg",
            "location": "의정부시",
            "type": "차",
            "time": 30
        },
        {
            "id": 3,
            "imageURL": "image.jpg",
            "location": "대구",
            "type": "차",
            "time": 210
        },
        {
            "id": 4,
            "imageURL": "daeguImage.jpg",
            "location": "대전",
            "type": "차",
            "time": 120
        },
        {
            "id": 5,
            "imageURL": "image.jpg",
            "location": "광주",
            "type": "차",
            "time": 240
        },
        {
            "id": 6,
            "imageURL": "daeguImage.jpg",
            "location": "수원시",
            "type": "차",
            "time": 45
        },
        {
            "id": 7,
            "imageURL": "image.jpg",
            "location": "울산",
            "type": "차",
            "time": 270
        },
        {
            "id": 8,
            "imageURL": "daeguImage.jpg",
            "location": "부천시",
            "type": "차",
            "time": 45
        }
    ]
}
```

### 여행은 살아보는거야 탭
![image](https://user-images.githubusercontent.com/74045466/119429014-f4f62880-bd48-11eb-8c38-5637b2120cc5.png)
- method: get
- url: /api/themeStayContent
- response:
```json
{
    "title": "어디서나, 여행은 살아보는 거야!",
    "themeStayContents": [
        {
            "id": 1,
            "title": "자연생활을 만끽할 수 있는 숙소",
            "imageURL": "image1.jpg"
        },
        {
            "id": 2,
            "title": "독특한 공간",
            "imageURL": "image2.jpg"
        },
        {
            "id": 3,
            "title": "반려동물 동반 가능",
            "imageURL": "image3.jpg"
        },
        {
            "id": 4,
            "title": "집 전체",
            "imageURL": "image3.jpg"
        }
    ]
}
```

## 검색 결과
![image](https://user-images.githubusercontent.com/74045466/119429357-a7c68680-bd49-11eb-805e-ef69fafa69a5.png)
- method: get
- url: /api/stay/search?checkIn={checkInDate}&checkOut={checkOutDate}&minPrice={minPrice}&maxPrice={maxPrice}&adult={adult}&child={child}&infant={infant}
  - example: /api/stay/search?checkIn=20210520&checkOut=20210523&minPrice=100000&maxPrice=150000&adult=2&child=2&infant=1
- response
```json
```
