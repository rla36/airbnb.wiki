## Dummy data 

### HeroImage 

```javascript
const DUMMY = {
  heroURL:
    "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/banner.jpg?raw=true",
};
```
### 가까운 여행지 둘러보기

```javascript
const DUMMY = {
  title: "가까운 여행지 둘러보기",
  contents: [
    {
      location: "서울",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "도보",
      time: 30,
    },
    {
      location: "의정부시",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "차",
      time: 50,
    },
    {
      location: "대구",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "차",
      time: 130,
    },
    {
      location: "대전",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "도보",
      time: 150,
    },
    {
      location: "광주",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "차",
      time: 200,
    },
    {
      location: "수원시",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "차",
      time: 120,
    },
    {
      location: "울산",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "차",
      time: 240,
    },
    {
      location: "부천시",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "차",
      time: 60,
    },
  ],
};
```

### 어디서나, 여행은 살아보는 거야!

```javascript
const DUMMY = {
    title: "어디서나, 여행은 살아보는 거야",
    contents: [
      {
        imageURL:
          "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/theme_1.jpg?raw=true",
        themaTitle: "자연생활을 만끽할 수 있는 장소",
      },
      {
        imageURL:
          "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/theme_2.jpg?raw=true",
        themaTitle: "독특한 공간",
      },
      {
        imageURL:
          "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/theme_3.jpg?raw=true",
        themaTitle: "집 전체",
      },
      {
        imageURL:
          "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/theme_all.jpg?raw=true",
        themaTitle: "반려동물 동반 가능",
      },
    ],
  };

```

```javascript
const DUMMY = {
  stayCount: 300,
  stays: [
    {
      id: 1,
      imgURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
      location: "계양구",
      category: "아파트",
      title: "title 1",
      option: {
        maxGuestCount: 3,
        roomType: "원룸",
        bedCount: 1,
        bathroomCount: 2,
      },
      amenities: ["주방", "무선인터넷", "에어컨"],
      pricePerNight: 82953,
      rating: 3.7,
      reviewCount: 127,
      coordinate: 1111,
    },
    {
      id: 2,
      imgURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
      location: "성북구",
      category: "아파트",
      title: "title 1",
      option: {
        maxGuestCount: 3,
        roomType: "원룸",
        bedCount: 1,
        bathroomCount: 1,
      },
      amenities: ["주방", "무선인터넷", "에어컨"],
      pricePerNight: 82953,
      rating: 5.0,
      reviewCount: 127,
      coordinate: 1111,
    },
    {
      id: 3,
      imgURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
      location: "광진구",
      category: "아파트",
      title: "title 1",
      option: {
        maxGuestCount: 4,
        roomType: "원룸",
        bedCount: 2,
        bathroomCount: 1,
      },
      amenities: ["주방", "무선인터넷"],
      pricePerNight: 82953,
      rating: 4.2,
      reviewCount: 127,
      coordinate: 1111,
    },
    {
      id: 4,
      imgURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
      location: "부평구",
      category: "아파트",
      title: "title 1",
      option: {
        maxGuestCount: 6,
        roomType: "원룸",
        bedCount: 2,
        bathroomCount: 1,
      },
      amenities: ["주방", "무선인터넷", "에어컨"],
      pricePerNight: 82953,
      rating: 4.2,
      reviewCount: 127,
      coordinate: 1111,
    },
    {
      id: 5,
      imgURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
      location: "구구구",
      category: "아파트",
      title: "title 1",
      option: {
        maxGuestCount: 2,
        roomType: "투룸",
        bedCount: 1,
        bathroomCount: 1,
      },
      amenities: ["주방", "무선인터넷", "에어컨"],
      pricePerNight: 82953,
      rating: 4.8,
      reviewCount: 90,
      coordinate: 1111,
    },
    {
      id: 6,
      imgURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
      location: "구일은구",
      category: "아파트",
      title: "title 1",
      option: {
        maxGuestCount: 3,
        roomType: "",
        bedCount: 1,
        bathroomCount: 1,
      },
      amenities: ["주방", "무선인터넷", "헤어드라이어"],
      pricePerNight: 82953,
      rating: 4.8,
      reviewCount: 12,
      coordinate: 1111,
    },
    {
      id: 7,
      imgURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
      location: "종로구",
      category: "아파트",
      title: "title 1",
      option: {
        maxGuestCount: 4,
        roomType: "",
        bedCount: 1,
        bathroomCount: 1,
      },
      amenities: ["주방", "무선인터넷", "헤어드라이어"],
      pricePerNight: 82953,
      rating: 4.8,
      reviewCount: 2423,
      coordinate: 1111,
    },
    {
      id: 8,
      imgURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
      location: "서대문구",
      category: "아파트",
      title: "title 1",
      option: {
        maxGuestCount: 4,
        roomType: "원룸",
        bedCount: 2,
        bathroomCount: 2,
      },
      amenities: ["주방", "무선인터넷", "에어컨"],
      pricePerNight: 82953,
      rating: 4.8,
      reviewCount: 532,
      coordinate: 1111,
    },
    {
      id: 9,
      imgURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
      location: "강남구",
      category: "아파트",
      title: "title 1",
      option: {
        maxGuestCount: 2,
        roomType: "원룸",
        bedCount: 1,
        bathroomCount: 1,
      },
      amenities: ["주방", "무선인터넷", "에어컨"],
      pricePerNight: 82953,
      rating: 4.8,
      reviewCount: 0,
      coordinate: 1111,
    },
    {
      id: 10,
      imgURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/way_1.jpg?raw=true",
      location: "서초구",
      category: "아파트",
      title: "title 1",
      option: {
        maxGuestCount: 1,
        roomType: "원룸",
        bedCount: 1,
        bathroomCount: 1,
      },
      amenities: ["주방", "무선인터넷", "에어컨"],
      pricePerNight: 82953,
      rating: 4.0,
      reviewCount: 111,
      coordinate: 1111,
    },
  ],
};


```

### Modal

```javascript
const DUMMY = {
  cleaningFee: 25996,
  serviceFee: 182468,
  occupancyTaxesAndFee: 18247,
};
```