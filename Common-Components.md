# Common Components

## Header.tsx
공통 헤더 컴포넌트 입니다.
아래 PR에서 확인 가능합니다.
- https://github.com/dnd-side-project/dnd-7th-10-frontend/pull/54

![image](https://user-images.githubusercontent.com/21301787/184503363-56b1c058-2a52-441e-817f-5b351c4c5e7f.png)


### Props
```js
// 컴포넌트 Props
interface Props extends PropsWithChildren {
  save?: boolean // 저장 버튼 유무
  onSavePress?: IHeaderButtonClickHandler // 저장 버튼이 있을 때 이벤트 리스터
  iconButtons?: IIconButton[] // 아이콘 버튼 배열
  // 뒤로가기 숨기기는 아직 구현되지 않았습니다.
}

// 아이콘 버튼 Props
export interface IIconButton {
  name: string // 반복문 키로 사용되는 이름입니다.
  source: ImageSourcePropType // require('~/assets/images/~') 형태의 파일 임포트입니다.
  onPress: IHeaderButtonClickHandler // 버튼이 클릭 되었을 때 이벤트 핸들러입니다.
}

export interface IHeaderButtonClickHandler {
  (event: GestureResponderEvent): void // IIconButton은 TouchableOpacity의 이벤트 타입을 사용합니다.
}
```

## Iuput.tsx
입력창 컴포넌트 입니다.  

<img src="https://user-images.githubusercontent.com/21301787/184503169-229c4e92-abc1-452e-ad3c-cd0ca1dedc24.png"/>

### Props
아직 미정입니다. UI만 구현되어있습니다.

## SectionTitle
섹션의 제목입니다.  
하단 이미지의 하늘색 부분입니다.  
![image](https://user-images.githubusercontent.com/21301787/184503411-3d8f087f-eac2-4364-8cf1-21a1378aa269.png)

### Props 
```js
interface Props {
  title: string // 섹션의 제목 텍스트입니다.
  plus?: boolean // 섹션에서 + 버튼이 필요한 경우 사용합니다.
  // 이벤트 핸들러는 아직 구현되지 않았습니다.
}

```
 
## SectionContent
섹션의 컨텐츠 래퍼 입니다.  
하단 이미지의 빨간색 부분이며, 동일한 여백을 위해 사용합니다.  
![image](https://user-images.githubusercontent.com/21301787/184503487-ebb665b2-cfd1-4543-99ad-6a0accc6604e.png)

### Props 
```js
// PropsWithChildren 을 사용하여 children을 받으며 별도의 props는 아직 없습니다.
```
## Tag
태그 입니다.  
`기본 태그`  
![image](https://user-images.githubusercontent.com/21301787/184503525-e063811b-2431-4492-a0bf-2433b82bd1bd.png)  

`<Tag remove />`  
![image](https://user-images.githubusercontent.com/21301787/184503529-d0f26a5b-825b-419d-bf7b-c44d5f776ca2.png)  

`<Tag selected>`  
![image](https://user-images.githubusercontent.com/21301787/184503532-e624162e-73a9-43e7-8ac7-fe512001f5dc.png)  

`<Tag fixed remove>`  
![image](https://user-images.githubusercontent.com/21301787/184503539-589dd945-fced-4592-866e-413b2faeb20b.png)  

### Props
```js
interface TagViewProps {
  selected?: boolean // 태그가 선택되었는지 여부입니다.
  fixed?: boolean // 태그가 아티클에 고정되었는지 여부입니다.
}
interface Props extends TagViewProps {
  text: string // 태그 텍스트입니다.
  remove?: boolean // 태그에 삭제 아이콘 출력 여부입니다.
  // 아직 삭제 핸들러는 구현되지 않았습니다.
}
```
 

## TagList
태그 리스트 입니다.

기본적으로 `row` 정렬이며 가로 넓이를 넘어가면 `wrap` 됩니다. `wrap` 토글은 아직 구현되지 않았습니다.  
![image](https://user-images.githubusercontent.com/21301787/184503616-524c45c5-8fd8-4edb-b572-71b4f568cdd3.png)  


![image](https://user-images.githubusercontent.com/21301787/184503624-ea19bc78-75c9-4ea9-aee2-b3c0d4a88314.png)  

### Props
아직 Props가 없습니다.
