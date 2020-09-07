```javascript
router.post('/login',isNotLoggedIn,(req,res,next)=>{
	passport.authenticate('local',(authError,user,info)=>{
		console.log('user',user);
		if(authError){
			console.error(authError);
			return next(authError);
		}
		if(!user){
			return res.redirect(`/?loginError=${info.message}`);
		}
		return req.login(user,(loginError)=>{
			if(loginError){
				console.error(loginError);
				return next(loginError);
			}
			return res.redirect('/home');
		});
	})(req,res,next);
});
```
1. 라우터 로그인 요청
```javascript 
router.post('/login',isNotLoggedIn,(req,res,next)=>{
```

2. 라우터에서 passport.authenticate 메서드 호출
```javascript 
passport.authenticate('local',(authError,user,info)=>{
```

3. 로그인 전략 수행
passport/localStrategy.js
```javascript 
module.exports = () => {
	passport.use(new LocalStrategy({
		usernameField: 'id',
		passwordField: 'password',
	}, function (username, password, done) {
		if (username === process.env.ID && password === process.env.PASSWORD) {
			done(null, username);
		}
		else {
			done(null, false, { message: '비밀번호가 일치하지 않습니다.' });
		}
	}));
}
```

4. 로그인 성공 시 사용자 정보 객체와 함께 req.login 호출
```javascript
return req.login(user,(loginError)=>{
```

5. req.login 메서드가 passport.serializeUser 호출
passport/index.js
```javascirpt
	passport.serializeUser((user,done)=>{ //로그인 사용자 정보가 user에 들어감
		done(null, user); 
	});
	
	passport.deserializeUser((user,done)=>{ //serializeUser의 user가 deserializeUser의 첫번째 인수 user에 들어감
		done(null,user); // req.user에 저장 (6. req.session에 사용자 아이디만 저장)
	});
```


<h2>로그인 이후 과정</h2>
1. 요청 들어옴<br>
2. 라우터에서 요청이 도달하기 전에 passport.session 미들웨어가 passport.deserializeUser 메소드 호출<br>
3. req.session에 저장된 아이디로 데이터 베이스에서 사용자 조회<br>
4. 조회된 사용자 정보를 req.user에 저장<br>
5. 라우터에서 req.user 객체 사용 가능
