# 📌 Login




### 💻 code
<details>
<summary>MemberController</summary>
<div markdown="1">

```java

// 회원가입 컨트롤러
@Slf4j
@Controller
public class RegisterController {

	@Autowired
	private MemberService memberService;

	//일반회원, 판매자회원 구분
	@PostMapping("register/{MemberType}")
	public String insertMember(@PathVariable("MemberType") String MemberType, MemberVO memberVO){
		// 일반 회원인경우
		if("general".equals(MemberType)){
			memberService.insertMember(memberVO);
		}
		// 판매자 회원인경우
		else if("seller".equals(MemberType)){
			memberService.insertMemberSeller(memberVO);
		}
		return "redirect:/member/login";
	}

	// 아이디 입력 값 Ajax 중복체크
	@GetMapping("member/uidCheck")
	@ResponseBody
	public Map<String, Integer> checkUid(@RequestParam("uid") String uid){
		
		Integer result = memberService.selectCheckUid(uid);

		Map<String, Integer> resultMap = new HashMap<>();
		resultMap.put("result", result);

		return resultMap;
	}
}

```

</div>
</details>