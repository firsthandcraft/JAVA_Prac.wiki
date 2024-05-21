#### 1. 싱글톤패턴
1-1.개념 
* 특정 클래스의 인스턴스를 1개만 생성하는것을 보장하는 디자인 패턴

1-2. 장점
* 메모리낭비를 줄인다.(최초 한번 new로 객체를 생성이후 해당 객체를 계속 사용할수 있다. )

1-3.특징
* 싱글톤 객체를 각기 변수마다 받아와도 똑같은 주소를 가리킨다.

1-4. 싱글톤 예시 
```java
//stage2.step4.storage
public class MapStorage {
    private static MapStorage clubStorage;
    //생성자가 "private"으로 선언되어 있어 외부에서 인스턴스를 직접 생성할 수 없다. 
    /* new 키워드로 생성이 불가하다. 
    예시 :this.clubMap = MapStorage.getInstance().getClubMap(); */

...
	public static MapStorage getInstance() {
        //static영역에 instance 객체를 생성
        //getInstance:: 정적 메소드를 통한 인스턴스 반환
		if (clubStorage == null) {
			clubStorage = new MapStorage(); 
            //최초 한번 new로 객체를 생성
		}
		
		return clubStorage; 
	}
    /* 어플리케이션에서 단 하나의 인스턴스만 존재하고, getInstance() 메소드를 통해서만 접근 가능하다.*/
...
}
```
```package club.stage3.step4.logic;


import club.stage3.step4.service.BoardService;
import club.stage3.step4.service.ClubService;
import club.stage3.step4.service.MemberService;
import club.stage3.step4.service.PostingService;
import club.stage3.step4.service.ServiceLycler;

public class ServiceLogicLycler implements ServiceLycler {
    private static ServiceLycler lycler;

    private ClubService clubService;
    private MemberService memberService;
    private BoardService boardService;
    private PostingServiceLogic postingService;


    public ServiceLogicLycler() {
        this.clubService = new ClubServiceLogic();
        this.memberService = new MemberServiceLogic();
        this.boardService = new BoardServiceLogic();
        this.postingService = new PostingServiceLogic();
        // 이거하면 createClubService...등등들 if 문안넣어도됨
    }

    public synchronized static ServiceLycler shareInstance(){
        if(lycler == null){
            lycler= new ServiceLogicLycler();
        }
        return lycler;
    }
    @Override
    public ClubService createClubService() {
//        if(clubService == null){
//            clubService= new ClubServiceLogic();
//        }
        return clubService;
    }

    @Override
    public MemberService createMemberService() {
//        if (memberService == null) {
//            memberService = new MemberServiceLogic();
//        }
        return memberService;
    }

    @Override
    public BoardService createBoardService() {
//        if (boardService == null) {
//            boardService = new BoardServiceLogic();
//        }
        return boardService;
    }

    @Override
    public PostingService createPostingService() {
//        if (postingService == null) {
//            postingService = new PostingServiceLogic();
//        }
        return postingService;
    }
}
혹은 
package javastory.club.stage3.step4.logic;

import javastory.club.stage3.step4.service.BoardService;
import javastory.club.stage3.step4.service.ClubService;
import javastory.club.stage3.step4.service.MemberService;
import javastory.club.stage3.step4.service.PostingService;
import javastory.club.stage3.step4.service.ServiceLycler;

public class ServiceLogicLycler implements ServiceLycler {
	//
	private static ServiceLycler lycler;
	
	private ClubService clubService;
	private MemberService memberService;
	private BoardService boardService;
	private PostingService postingService;
	

	
	public synchronized static ServiceLycler shareInstance() {
		//
		if (lycler == null) {
			lycler = new ServiceLogicLycler();
		}
		
		return lycler;
	}

	@Override
	public ClubService createClubService() {
		//
		if (clubService == null) {
			clubService = new ClubServiceLogic();
		}
		return clubService;
	}

	@Override
	public MemberService createMemberService() {
		//
		if (memberService == null) {
			memberService = new MemberServiceLogic();
		}
		return memberService;
	}

	@Override
	public BoardService createBoardService() {
		//
		if (boardService == null) {
			boardService = new BoardServiceLogic();
		}
		return boardService;
	}

	@Override
	public PostingService createPostingService() {
		//
		if (postingService == null) {
			postingService = new PostingServiceLogic();
		}
		return postingService;
	}
}

```
