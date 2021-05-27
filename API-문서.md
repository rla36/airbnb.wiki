- root url: 13.125.170.109:8080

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
### 검색 조건에 맞는 숙소 목록 조회하기
<img width="651" alt="제목 없음" src="https://user-images.githubusercontent.com/74045466/119430020-f4f72800-bd4a-11eb-975f-fc0a7461c5d3.png">  

- method: get  
- url: /api/stay/search?lat={위도}&lng={경도}&checkIn={checkInDate}&checkOut={checkOutDate}&minPrice={minPrice}&maxPrice={maxPrice}&adult={adult}&child={child}&infant={infant}
  - example: /api/stay/search?lat=-32.87044&lng=151.199025&checkIn=20210520&checkOut=20210523&minPrice=100000&maxPrice=150000&adult=2&child=2&infant=1  
- response  
```json
{
    "stayCount": 2,
    "stays": [
        {
            "id": 1,
            "imageURL": "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
            "location": "서초구",
            "category": "아파트",
            "title": "Spacious and Comfortable cozy house #4",
            "option": {
                "id": 1,
                "maxGuestCount": 3,
                "roomType": "원룸",
                "bedCount": 1,
                "bathroomCount": 1
            },
            "amenities": [
                "주방",
                "무선인터넷",
                "에어컨",
                "헤어 드라이기"
            ],
            "pricePerNight": 82953,
            "rating": 4.8,
            "reviewCount": 2,
            "coordinate": 1111.0
        },
        {
            "id": 2,
            "imageURL": "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
            "location": "북극",
            "category": "이글루",
            "title": "크롱과 뽀로로의 이글루",
            "option": {
                "id": 2,
                "maxGuestCount": 3,
                "roomType": "투룸",
                "bedCount": 2,
                "bathroomCount": 2
            },
            "amenities": [
                "주방",
                "무선인터넷",
                "헤어 드라이기"
            ],
            "pricePerNight": 50000,
            "rating": 4.933333333333334,
            "reviewCount": 3,
            "coordinate": 1234.0
        }
    ]
}
```
! 새로운 정보를 추가하지 않는 단순 조희이므로 get method를 사용해야하며, 따라서 body가 없으므로 url에 검색 조건을 다는 것이 좋을 것 같다. 

### 검색된 숙소 상세 조회하기(iOS)
![image](https://user-images.githubusercontent.com/74045466/119431580-cc246200-bd4d-11eb-9a1c-7c85cac476f6.png)

- method: get
- url: /api/stay/search?checkIn={checkInDate}&checkOut={checkOutDate}&minPrice={minPrice}&maxPrice={maxPrice}&adult={adult}&child={child}&infant={infant}/{stayID}
- response
```json
{
    "id": 1,
    "imageURL": "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
    "location": "서초구",
    "category": "아파트",
    "title": "Spacious and Comfortable cozy house #4",
    "option": {
        "id": 1,
        "maxGuestCount": 3,
        "roomType": "원룸",
        "bedCount": 1,
        "bathroomCount": 1
    },
    "amenities": [
        "주방",
        "무선인터넷",
        "에어컨",
        "헤어 드라이기"
    ],
    "pricePerNight": 82953,
    "rating": 4.8,
    "reviewCount": 2,
    "coordinate": 1111.0,
    "host": {
        "id": 1,
        "name": "Jong",
        "imageURL": "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/host_3.jpg?raw=true"
    },
    "description": "강남역 5번 출구에서 도보로 이동 가능"
}
```
! 상세보기 이미지 여러장 - imageURL은 썸네일, 대표 이미지로 하고 detailImageURL 추가로 보내드려야할 것 같다. 
