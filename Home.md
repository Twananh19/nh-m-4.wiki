Welcome to the nh-m-4 wiki!
## Tuần 2
 - Tại sao string trong dart là chữ hoa

void main() {
  var fillableList = new List<int>.filled(3, 1, growable: true);
  //List length =3, default value =1, growable
 fillableList[0]= 5;
 fillableList[2] = 8;
  fillableList.add(9); // thêm phân tử
  fillableList.remove(8); // loại phần tử có giá trị là 8

  
  for (var i = 0; i < fillableList.length; i++) {
    print(fillableList[i]);
  }
}
