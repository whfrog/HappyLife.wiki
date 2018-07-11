// 패턴체크

	import java.util.regex.Pattern;
	
		char ch=name.charAt(i);
	
		if(!Pattern.matches("[가-힝]",ch+"")){	
			throw new IllegalArgumentException();
		}
	
// replace, 대소문자 변환

	originalStr=originalStr.replaceAll(" ","").toLowerCase();
	anagramStr=anagramStr.replaceAll(" ","").toLowerCase();
	retData[i] = saleKind[i].replaceAll("[^\uAC00-\uD7A3xfe0-9a-zA-Z\\s]", "").replaceAll(" ", "").toLowerCase();

// substring
// index 0 부터 3의 앞자리까지 return

	System.out.println("abcdefg".substring(0,3));

// String을 char array로 변환

	char[]chars=originalStr.toCharArray();
	for(char c:chars){}

// 배열 출력

	for(int[] tmp : result){
		System.out.println(Arrays.toString(tmp));
	}

// 배열 복사
// clone과 arraycopy이 차이점이 뭘까?

	int[]result=data.clone();
	System.arraycopy(temp,0, data, 0, temp.length);

// Intensive Programming Course
// for-each 인덱스를 사용할 수 없음

// 단축키
// 출력: sysout+ctrl+space
// 블럭주석:ctrl+shift+/
// 해지:ctrl+shift+\
// 실행:ctrl+f11 
// import:ctrl+shift+o 
// format:ctrl+shift+f

// 참고 코드 : 세 자리 숫자 135를 1, 3, 5로 분리하는 코드

	int number=135;
	
	int num1=number/100;
	int num2=(number-100*num1)/10;
	int num3=(number-100*num1)%10;

// 소수점 이하 몇자리에서 반올림
// 방법1. DecimalFormat을 사용하는 경우 

	double avg=sum/count;
	
	DecimalFormat df=new DecimalFormat("###.##");
	System.out.println(df.format(avg));
	
// 방법2. *, /를 사용하는 방법

	System.out.println(Math.round(avg*100)/100.0);

// split후 특정배열만 참조하는 경우

	String year=s.split("/")[0];

// 문자에서 null 비교

	if(title==null||title.length()<4){
	if(title!=null&&title.length()>=4){

// Array List에서 중간에 내용을 삭제가 필요한 경우
// 새로운 array list를 만들어서 필요한 내용만 add한다.

// Set, List, Map      

	// ArrayList : 순서가 있는 저장공간(중복 허용), 순서정렬을 위해서 사용
	// HashSet TreeSet : 집합적인 저장공간(중복 허용하지 않음)
	// HashMap TreeMap : 키와 값으로 데이터 변환(키 중복 허용하지 않음)

// 문자 정렬하기

	TreeSet<String> strList = new TreeSet<>();

// StringTokenizer : 특수문자를 처리하기에 좋음. \ {} [] (), token으로 return됨
// split : 정규식을 표현하기에 좋음. String[]로 return됨

// 숫자 format \382,000 형태로 출력됨

	NumberFormat nf=NumberFormat.getCurrencyInstance(Locale.KOREA);
	System.out.println("정가 : "+nf.format(price)+" ( 할인율 : "+discountRate+"% )");

// 가장 많이 사용된 문자 계산

	HashMap<String,Integer>countList=new HashMap<>();
	
	for(String s:list){
		if(countList.containsKey(s)){
			countList.put(s,countList.get(s)+1);
		} else {
			countList.put(s,1);
		}
	}

// 정렬방법

	// 오름차순인 경우 o1 - o2
	// 내림차순인 경우 o2 - o1
	
	// Collection인 경우 Collections.sort(list, comp)
	// ArrayList, LinkedList
	// Array인 경우 Arrays.sort(list, comp)
	// String[][], Integer[]
	
	Collections.sort(list, comp);
	
	Comparator<int[]> comp = new Comparator<int[]>() {
	
		@Override
		public int compare(int[] o1, int[] o2) {
			// TODO Auto-generated method stub
			int no1 = o1[0];
			int no2 = o2[0];
	
			if (no1 == no2) {
				int startTime1 = o1[1] * 60 + o1[2];
				int startTime2 = o2[1] * 60 + o2[2];
				return startTime1 - startTime2;
			} else {
				return no1 - no2;
			}
		}
	};

// int to string 변환

	String.valueOf(in);
	Integer.toString(in);

// 특정문자의 위치 찾기

	int x=sortedBooks.get(i).indexOf("_");

// 특정문자 일치

	product.matches("^["+kind+"]+$")

// set에 넣어서 중복제거하고,
// list에 넣어서 정렬

// set에 넣은 값을 가져오는 방법

	HashSet<String> set = new HashSet<String>();
	for(String s : set){


// 배열 복사
// strList에 값을 add

	ArrayList<String>orderList=new ArrayList<>(strList);
			String[] strList = {"a", "b", "c"};
			ArrayList<String> arrList = new ArrayList<String>();
			Collections.addAll(arrList, strList);

// set to ArrayList
// 변수를 선언하면서 add

	HashSet<String> set = new HashSet<String>();
	ArrayList<String> list = new ArrayList<String>();

// set to ArrayList
// 전체를 add

	list.addAll(set);
	
// ArrayList to set

	ArrayList<String>list=new ArrayList<String>(set);

// ArrayList to 배열

	selectList=tempTable.toArray(selectList);

// ArrayList to 배열
// 전체 배열 교체가 아니라 특정자리만 바꾸기

	retData=list.toArray(retData);
	System.arraycopy(list.toArray(),0,retData,0,list.size());

// 배열의 내용물 비교

	Arrays.equals(originList,anagramList);

// 정규표현식

	"^[0-9]{6}-[1-4][0-9]{6}$"
	"^\\d{4}-\\d{4}-\\d{4}-\\d{4}$"

// BigInteger

	BigInteger result = BigInteger.ONE;

// BigInteger to int 전환

	num.intValue();

// BigInteger 연산

	result = result.multiply(BigInteger.valueOf(i));

// 2차원 배열 대각선 검색

			for (int diag = 0; diag < matrix.length + matrix.length - 1; diag++) {
				int x = diag < matrix.length ? (matrix.length - diag - 1) : 0;
				int y = diag < matrix.length ? 0 : diag - matrix.length + 1;
	
				StringBuffer sb = new StringBuffer();
				while (x < matrix.length && y < matrix.length) {
					sb.append(matrix[x][y]);
					x++;
					y++;
				}
			}

// 숫자

	int startTime = Integer.MAX_VALUE;
	int endTime = Integer.MIN_VALUE;

// 문자패턴 검색

	Pattern p = Pattern.compile(include);
	Matcher m = p.matcher(input);
			
	int count = 0;
	for(int j = 0; m.find(j); j=m.start()+1) {
	    count++;
	}

// 분석함수 - 순위
	
	NTILE(4) OVER (ORDER BY a.PostalCode) AS Quartile  
	dense_rank() over (partition by i.locationID order by i.quantity desc) as rank

	ROW_NUMBER는 모든 행을 순차적으로 번호 지정합니다.(예: 1, 2, 3, 4, 5) 
	RANK는 순위 동률에 대해 동일한 숫자 값을 제공합니다.(예: 1, 2, 2, 4, 5)
	DENSE_RANK는 순위값에 격차가 없이 각 행의 순위를 반환합니다. (예: 1, 2, 2, 3, 4)
	NTILE은 정렬된 파티션의 행을 지정된 수의 그룹으로 분산시킵니다. 1부터 시작합니다. 

// 분석함수 - 합계
	
	sum(a.계좌잔액) over()
	sum(a.계좌잔액) over(partition by a.고객번호)

// null 처리

	count(*) null 포함
	count(columeName) null 제외
	count(distinct(columeName)) 중복되지 않고 null 제외
	sum() null 제외