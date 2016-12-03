1091080 정재혁 웹프레임워크 과제

1. Subject 클래스에 id, year, semester, code, name, division, grade 지역 변수를 만든다.
2. MySQL에 나의 수강내역을 모두 업로드 한다.
3. SubjectDAO 에서 sql 문을 subject 테이블에서 데이터를 가져오도록 변경한다.
4. SubjectMapper 에서 추출한 테이블을 맵핑하도록 설정해준다.
5. home.jsp 에 1~4번 항목을 만들고 클릭할 경우 넘어가는 Request를 설정해준다.
6. SubjectController 에서 넘어온 Request를 RequestMapping 으로 각자의 메소드에 맵핑시켜준다.

 6-1. 학기별 총학점 출력을 위해 subjectService.getCurrent() 를 이용하여 모든 데이터를 가져온 후
      HashMape<String,Integer> 을 만들어서 year+semester를 스트링타입으로 키값으로 설정하고 subject.getGrade()
      를 이용하여 sum += grade; 하여 sum 값을 HashMap 에 value로 계속 갱신해 가며 저장한다.
      로직 수행 후 저장된 해쉬맵을 jsp 페이지로 Model 에 저장하여 넘겨준 후 jsp 페이지에서 출력해준다.
      
      jsp페이지에서는 테이블 형식으로 각 key값과 value를 출력하고 상세보기 를 클릭 할 경우 
      //<a href="${pageContext.request.contextPath}/subjectsForSemester?semester=${subject.key}">상세보기</a>
      a태그를 이용하여 선택된 항목의 key값을 다시 컨트롤러로 보내준다. 그 후 컨트롤러에서는 
                //String[] arr;
		//arr = semester.split("-");
		//int year = Integer.parseInt(arr[0]);
		//int sem = Integer.parseInt(arr[1]);
      넘겨진 key값을 split 하여 각각 year와 sem 에 저장하고 db에서 year값과 sem 값에 해당하는 데이터들만 list에 담아서 다시 jsp 
      페이지로 넘겨준다.

 6-2. 이수 구분별 학점 출력도 위 내용과 같이 key값에 해당하는 value 값을 sum 변수를 이용하여 저장하여 준다.
      위 메소드와 다른점은 이수구분의 값이 매번 다르기 때문에 비교부분에서 map.getOrDefault(key,0) 을 이용하여 키값이 있으면 얻어
      오고 없을 시 0을 가져와서 sum 값을 계속 갱신하고 value 값에 저장해 준 후 jsp 페이지로 해쉬맵을 전달하고 view 에서는 가져온
      맵의 데이터들을 출력 해 주며 마지막 총합 부분은 jstl core 태그를 이용하여 
      	//<c:set var="sum" value="0"></c:set>
           //forEach 부분에서 
	   //<c:set var="sum" value="${sum+subject.value}"></c:set>
           태그를 이용하여 sum 값을 더해서 출력해준다.
        //<tr>
	
			//<td>합계</td>
			//<td>${sum}</td>
	//</tr>

 6-3. 수강신청 페이지는 2017 - 1 의 입력은 select 태그를 이용하여 고정되도록 하였고, 이수구분도 select 를 이용하여 직접 입력하지            
      않아도 되도록 테이블을 만들고, 과목 code와 과목명만을 text타입을 이용하여 입력받아서 Controller로 전달하여 DB에 입력합니다.

 6-4. 수강신청 조회 페이지는 controller 에서 year == 2017 , semester == 1 인 데이터만 뽑아서 ArrayList에 담아서 전달합니다.


저는 DB에서 데이터를 조작할 때 SubjectDAO 에서 sql 문을 바꿔서 데이터를 추출하려고 하였으나 그렇게 될 경우 입력된 데이터 값에 유연한 컨트롤이 안될 것 같아서 새로운 년도와 학기가 들어와도 계속 자동으로 갱신될 수 있도록 hashmap을 이용하여 출력을 하도록 하였습니다. 
새로운 년도와 학기 데이터가 입력되어도 jsp출력 부분에서는 전혀 건드리지 않고 controller 부분에서 전부 처리한 결과를 넘겨주기 때문에 좀더 유연하게 사용 할 수 있을 것 같다고 생각했습니다.