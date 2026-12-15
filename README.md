-- ForgeGui | qualquer jogo
local function ForgeGui(K)
local TS,UIS,H,L=game:GetService("TweenService"),game:GetService("UserInputService"),game:GetService("HttpService"),game:GetService("LogService")
local W=Color3.new(1,1,1)
local function C(r,g,b)return Color3.fromRGB(r,g,b)end
local function N(c,p,r)local i=Instance.new(c)for k,v in pairs(p)do i[k]=v end i.Parent=r return i end
local function R(i,r)N("UICorner",{CornerRadius=UDim.new(0,r)},i)end
local function tw(o,t,p,s,d)TS:Create(o,TweenInfo.new(t,s or Enum.EasingStyle.Quad,d or Enum.EasingDirection.Out),p):Play()end
local gui=(pcall(gethui)and gethui())or game:GetService("CoreGui")
local req=(syn and syn.request)or http_request or request
local sg=N("ScreenGui",{Name="ForgeGui",ResetOnSpawn=false,DisplayOrder=100},gui)
local panel=N("Frame",{Size=UDim2.new(0,280,0,340),AnchorPoint=Vector2.new(.5,.5),Position=UDim2.new(.5,0,.5,0),BackgroundColor3=C(20,20,26),ClipsDescendants=true},sg)
R(panel,14)N("UIStroke",{Color=C(70,70,90)},panel)
local sc=N("UIScale",{},panel)
local open=true
local function toggle(o)
	if o==nil then o=not open end open=o
	if o then panel.Visible=true sc.Scale=.01 tw(sc,.35,{Scale=1},Enum.EasingStyle.Back)
	else tw(sc,.25,{Scale=.01},Enum.EasingStyle.Quad,Enum.EasingDirection.In)task.delay(.26,function()if not open then panel.Visible=false end end)end
end
local top=N("Frame",{Size=UDim2.new(1,0,0,34),BackgroundColor3=C(28,28,36)},panel)R(top,14)
N("TextLabel",{Size=UDim2.new(0,110,1,0),Position=UDim2.new(0,10,0,0),BackgroundTransparency=1,Text="Forge Game",TextColor3=W,Font=Enum.Font.GothamBold,TextSize=14,TextXAlignment=Enum.TextXAlignment.Left},top)
local function B(t,sz,pos,col,par,fs,z)
	local b=N("TextButton",{Size=sz,Position=pos,BackgroundColor3=col,Text=t,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=fs or 12,ZIndex=z or 1},par)R(b,10)return b
end
local pb=B("Gemini",UDim2.new(0,84,0,22),UDim2.new(1,-124,0,6),C(55,55,75),top)
local xb=B("X",UDim2.new(0,26,0,22),UDim2.new(1,-32,0,6),C(170,50,60),top)
xb.MouseButton1Click:Connect(function()toggle(false)end)
-- arrastar
local dr,ds,dp
top.InputBegan:Connect(function(i)
	if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
		dr,ds,dp=true,i.Position,panel.Position
		i.Changed:Connect(function()if i.UserInputState==Enum.UserInputState.End then dr=false end end)
	end
end)
UIS.InputChanged:Connect(function(i)
	if dr and(i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch)then
		local d=i.Position-ds panel.Position=UDim2.new(dp.X.Scale,dp.X.Offset+d.X,dp.Y.Scale,dp.Y.Offset+d.Y)
	end
end)
-- bolinha do robô
local bb=N("TextButton",{Size=UDim2.new(0,52,0,52),Position=UDim2.new(0,12,.4,0),BackgroundColor3=C(28,28,40),Text="",AutoButtonColor=false,ZIndex=30},sg)
R(bb,26)N("UIStroke",{Color=C(88,101,242),Thickness=2},bb)
for _,p in ipairs{{2,7,-1,6,C(180,185,255),1},{6,6,-3,2,C(255,90,100),3},{32,24,-16,13,C(205,210,230),7},{6,6,-10,20,C(40,220,255),3},{6,6,4,20,C(40,220,255),3},{14,3,-7,30,C(70,75,100),2},{22,8,-11,39,C(150,155,185),4}}do
	R(N("Frame",{Size=UDim2.new(0,p[1],0,p[2]),Position=UDim2.new(.5,p[3],0,p[4]),BackgroundColor3=p[5],BorderSizePixel=0,ZIndex=31},bb),p[6])
end
bb.MouseButton1Click:Connect(function()
	tw(bb,.12,{Size=UDim2.new(0,44,0,44)})task.delay(.12,function()tw(bb,.2,{Size=UDim2.new(0,52,0,52)},Enum.EasingStyle.Back)end)
	toggle()
end)
-- chat
local chat=N("ScrollingFrame",{Size=UDim2.new(1,-16,1,-112),Position=UDim2.new(0,8,0,66),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=3,CanvasSize=UDim2.new(),AutomaticCanvasSize=Enum.AutomaticSize.Y},panel)
N("UIListLayout",{Padding=UDim.new(0,6),SortOrder=Enum.SortOrder.LayoutOrder},chat)
local ord=0
local function down()task.defer(function()chat.CanvasPosition=Vector2.new(0,1e6)end)end
local function msg(t,u)
	ord+=1
	local l=N("TextLabel",{AutomaticSize=Enum.AutomaticSize.Y,Size=UDim2.new(1,-6,0,0),BackgroundColor3=u and C(88,101,242)or C(38,38,50),Text=t,TextColor3=W,Font=Enum.Font.Gotham,TextSize=12,TextWrapped=true,TextXAlignment=Enum.TextXAlignment.Left,LayoutOrder=ord},chat)
	R(l,8)N("UIPadding",{PaddingLeft=UDim.new(0,8),PaddingRight=UDim.new(0,8),PaddingTop=UDim.new(0,6),PaddingBottom=UDim.new(0,6)},l)down()
end
local box=N("TextBox",{Size=UDim2.new(1,-62,0,32),Position=UDim2.new(0,8,1,-40),BackgroundColor3=C(34,34,44),Text="",PlaceholderText="Peça algo para a IA criar...",TextColor3=W,PlaceholderColor3=C(140,140,160),Font=Enum.Font.Gotham,TextSize=12,ClearTextOnFocus=false,TextXAlignment=Enum.TextXAlignment.Left},panel)
R(box,10)N("UIPadding",{PaddingLeft=UDim.new(0,8)},box)
local sb=B("Enviar",UDim2.new(0,42,0,32),UDim2.new(1,-50,1,-40),C(88,101,242),panel,10)
-- janela de API
local function ask(name,cb,scr,bt)
	local m=N("Frame",{Size=UDim2.new(),AnchorPoint=Vector2.new(.5,.5),Position=UDim2.new(.5,0,.5,0),BackgroundColor3=C(30,30,42),ZIndex=20,ClipsDescendants=true},scr and sg or panel)
	R(m,12)N("UIStroke",{Color=C(88,101,242),Thickness=1.5},m)
	N("TextLabel",{Size=UDim2.new(1,-16,0,40),Position=UDim2.new(0,8,0,8),BackgroundTransparency=1,Text="Cole a API do "..name,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=14,TextWrapped=true,ZIndex=21},m)
	local kb=N("TextBox",{Size=UDim2.new(1,-24,0,32),Position=UDim2.new(0,12,0,56),BackgroundColor3=C(20,20,28),Text="",PlaceholderText="API key",TextColor3=W,Font=Enum.Font.Gotham,TextSize=12,ClearTextOnFocus=false,ZIndex=21},m)R(kb,8)
	local ok=B(bt or "OK",UDim2.new(.5,-16,0,30),UDim2.new(0,12,0,100),C(88,101,242),m,12,21)
	local cn=B("Cancelar",UDim2.new(.5,-16,0,30),UDim2.new(.5,4,0,100),C(60,60,75),m,12,21)
	tw(m,.35,{Size=UDim2.new(0,scr and 270 or 230,0,144)},Enum.EasingStyle.Back)
	local function close()tw(m,.25,{Size=UDim2.new()})task.wait(.26)m:Destroy()end
	ok.MouseButton1Click:Connect(function()if #kb.Text>5 then cb(kb.Text)end close()end)
	cn.MouseButton1Click:Connect(close)
end
local function note(t,s)
	local f=N("Frame",{Size=UDim2.new(0,270,0,0),AutomaticSize=Enum.AutomaticSize.Y,Position=UDim2.new(1,10,0,20),BackgroundColor3=C(25,25,32),ZIndex=50},sg)
	R(f,10)N("UIStroke",{Color=C(230,80,90),Thickness=1.5},f)
	N("UIPadding",{PaddingLeft=UDim.new(0,10),PaddingRight=UDim.new(0,10),PaddingTop=UDim.new(0,8),PaddingBottom=UDim.new(0,8)},f)
	N("TextLabel",{Size=UDim2.new(1,0,0,0),AutomaticSize=Enum.AutomaticSize.Y,BackgroundTransparency=1,Text=t,TextColor3=W,Font=Enum.Font.GothamMedium,TextSize=12,TextWrapped=true,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=51},f)
	tw(f,.4,{Position=UDim2.new(1,-280,0,20)},Enum.EasingStyle.Quint)task.wait(s)
	tw(f,.4,{Position=UDim2.new(1,10,0,20)},Enum.EasingStyle.Quint,Enum.EasingDirection.In)task.wait(.4)f:Destroy()
end
-- provedores
local list,cur={"Gemini","ChatGPT","Claude","DeepSeek"},"Gemini"
local keys={Gemini=K.Gemini or"",ChatGPT=K.ChatGPT or"",Claude=K.Claude or"",DeepSeek=K.DeepSeek or""}
local FILE="ForgeGui.json"
local function save()pcall(function()writefile(FILE,H:JSONEncode({base=K.Gemini,keys=keys,prov=cur}))end)end
pcall(function()
	if isfile(FILE)then
		local d=H:JSONDecode(readfile(FILE))
		for k,v in pairs(d.keys)do if v~=""and(k~="Gemini"or d.base==K.Gemini)then keys[k]=v end end
		if table.find(list,d.prov)and keys[d.prov]~=""then cur=d.prov pb.Text=cur end
	end
end)
local function setp(n)cur=n pb.Text=n save()msg("IA trocada para "..n)end
-- renovar API
local rb=B("Renovar API",UDim2.new(0,96,0,24),UDim2.new(0,8,0,38),C(40,150,90),panel,12)
local mb=B("mais",UDim2.new(0,44,0,24),UDim2.new(0,110,0,38),C(55,55,75),panel,12)
local function nm()return cur=="Gemini"and"Google Gemini"or cur end
rb.MouseButton1Click:Connect(function()
	ask(nm(),function(k)keys[cur]=k save()msg("API renovada! Pode mandar seu pedido.")end)
end)
mb.MouseButton1Click:Connect(function()
	local f=N("Frame",{Size=UDim2.new(),AnchorPoint=Vector2.new(.5,.5),Position=UDim2.new(.5,0,.5,0),BackgroundColor3=C(30,30,42),ZIndex=25,ClipsDescendants=true},panel)
	R(f,12)N("UIStroke",{Color=C(40,150,90),Thickness=1.5},f)
	N("TextLabel",{Size=UDim2.new(1,-20,0,150),Position=UDim2.new(0,10,0,10),BackgroundTransparency=1,Text="Quando você usa essa opção é porque o seu script parou de funcionar e apareceu algum erro. Então, vá até o Google, pesquise por Google AI Studio, clique em criar API, crie uma API, copie ela e cole no jogo. E o seu script vai funcionar novamente.",TextColor3=W,Font=Enum.Font.Gotham,TextSize=13,TextWrapped=true,TextXAlignment=Enum.TextXAlignment.Left,TextYAlignment=Enum.TextYAlignment.Top,ZIndex=26},f)
	local ok=B("Entendi",UDim2.new(1,-20,0,30),UDim2.new(0,10,0,166),C(88,101,242),f,12,26)
	tw(f,.35,{Size=UDim2.new(0,250,0,206)},Enum.EasingStyle.Back)
	ok.MouseButton1Click:Connect(function()tw(f,.25,{Size=UDim2.new()})task.wait(.26)f:Destroy()end)
end)
pb.MouseButton1Click:Connect(function()
	local n=list[table.find(list,cur)%#list+1]
	if keys[n]==""then ask(n,function(k)keys[n]=k setp(n)end)else setp(n)end
end)
local SYS=[[Você é a Forge, IA que constrói mapas e jogos completos no Roblox. Seu código Lua roda com loadstring em um executor, sem sandbox. Liberdade total: mudar Lighting/céu/chão, apagar objetos (:Destroy()), criar Parts, Models, luzes, interfaces (ScreenGui em LocalPlayer.PlayerGui, ResetOnSpawn=false) e programar a lógica. Se houver RemoteEvents de construção na lista, use :FireServer; senão construa no workspace.
Regras: mapa bonito e detalhado, peças Anchored=true com nomes claros. Faça 8 a 15 passos pequenos e independentes (cada um declara seus services). Se já houver objetos (veja a lista), apague e refaça bloco por bloco quando for melhor. Tudo em cerca de 1 minuto, sem loops longos, sem require/HttpService. Pegue o personagem com LocalPlayer.Character or CharacterAdded:Wait(). Se receber erros, devolva só passos de correção.
Formato OBRIGATÓRIO: uma frase curta de resumo e depois cada passo assim:
=====STEP Nome do passo=====
código lua puro (sem ```)]]
local hist={}
local function scan()
	local t,r={},{}
	for _,c in ipairs(workspace:GetChildren())do if #t<80 and not c:IsA("Terrain")and not c:IsA("Camera")and not game.Players:GetPlayerFromCharacter(c)then t[#t+1]=c.Name.."("..c.ClassName..")"end end
	for _,c in ipairs(game.ReplicatedStorage:GetDescendants())do if(c:IsA("RemoteEvent")or c:IsA("RemoteFunction"))and #r<30 then r[#r+1]=c:GetFullName()end end
	return table.concat(t,", ").."\nRemotes: "..(#r>0 and table.concat(r,", ")or"nenhum")
end
local function ai()
	local k=keys[cur]if k==""then return nil,"DEAD"end
	local u,h,b
	if cur=="Gemini"then
		local c={}for _,m in ipairs(hist)do c[#c+1]={role=m.role=="user"and"user"or"model",parts={{text=m.text}}}end
		u="https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-flash-lite-preview:generateContent?key="..k
		h={["Content-Type"]="application/json"}b={systemInstruction={parts={{text=SYS}}},contents=c}
	elseif cur=="Claude"then
		local m={}for _,x in ipairs(hist)do m[#m+1]={role=x.role,content=x.text}end
		u="https://api.anthropic.com/v1/messages"h={["Content-Type"]="application/json",["x-api-key"]=k,["anthropic-version"]="2023-06-01"}
		b={model="claude-haiku-5-5",max_tokens=8000,system=SYS,messages=m}
	else
		local m={{role="system",content=SYS}}for _,x in ipairs(hist)do m[#m+1]={role=x.role,content=x.text}end
		local g=cur=="ChatGPT"
		u=g and"https://api.openai.com/v1/chat/completions"or"https://api.deepseek.com/chat/completions"
		h={["Content-Type"]="application/json",Authorization="Bearer "..k}b={model=g and"gpt-4o-mini"or"deepseek-chat",messages=m}
	end
	local o,r=pcall(req,{Url=u,Method="POST",Headers=h,Body=H:JSONEncode(b)})
	if not o or not r then return nil,"falha na conexão"end
	local o2,d=pcall(H.JSONDecode,H,r.Body)
	if not o2 then return nil,"resposta inválida"end
	if d.error then
		local m=tostring(d.error.message or d.error):lower()local c=tonumber(d.error.code)or 0
		if c==401 or c==403 or c==429 or m:find("api key")or m:find("quota")or m:find("expired")or m:find("permission")or m:find("billing")then return nil,"DEAD"end
		return nil,m
	end
	local t
	if cur=="Gemini"then
		local p=d.candidates and d.candidates[1]and d.candidates[1].content and d.candidates[1].content.parts
		if p then t=""for _,x in ipairs(p)do t..=x.text or""end end
	elseif cur=="Claude"then t=d.content and d.content[1]and d.content[1].text
	else t=d.choices and d.choices[1]and d.choices[1].message and d.choices[1].message.content end
	return t,not t and"IA não respondeu"or nil
end
local function parse(s)
	local m={}for a,n,b in s:gmatch("()=====STEP%s+([^\n]-)=====()")do m[#m+1]={a=a,n=n,b=b}end
	local intro=(m[1]and s:sub(1,m[1].a-1)or s):gsub("^%s+",""):gsub("%s+$","")
	local st={}
	for i,x in ipairs(m)do
		local c=s:sub(x.b,m[i+1]and m[i+1].a-1 or #s):gsub("```%a*",""):gsub("^%s+",""):gsub("%s+$","")
		st[#st+1]={n=x.n,c=c}
	end
	return intro,st
end
local function exec(s)
	local er={}
	local cn=L.MessageOut:Connect(function(m,t)if t==Enum.MessageType.MessageError then er[#er+1]=m end end)
	local f,e=loadstring(s.c)
	if not f then er[1]="sintaxe: "..tostring(e)else local o,e2=pcall(f)if not o then er[#er+1]=tostring(e2)end end
	task.wait(.4)cn:Disconnect()return er
end
-- fluxo
local busy,run=false
local function dead(txt)
	local w=cur
	task.spawn(note,w=="Gemini"and"A API do script parou de funcionar. Então vá até o Google, pesquise Google AI Studio, clique em criar API, pegue sua API e coloque aí."or"A API do "..w.." parou de funcionar. Coloque uma nova API.",10)
	msg("A API parou de funcionar. Cole uma nova para continuar.")
	ask(w=="Gemini"and"Google Gemini"or w,function(k)keys[w]=k save()msg("Conectado! Refazendo seu pedido...")task.spawn(run,txt)end,true,"Conectar")
end
function run(txt)
	busy=true ord+=1
	local it=N("Frame",{Size=UDim2.new(1,-6,0,50),BackgroundColor3=C(38,38,50),LayoutOrder=ord},chat)R(it,8)
	local dots=N("TextLabel",{Size=UDim2.new(0,60,0,18),Position=UDim2.new(0,8,0,4),BackgroundTransparency=1,Text=".",TextColor3=W,Font=Enum.Font.GothamBold,TextSize=18,TextXAlignment=Enum.TextXAlignment.Left},it)
	local tl=N("TextLabel",{Size=UDim2.new(1,-16,0,16),Position=UDim2.new(0,8,0,4),BackgroundTransparency=1,Text="",TextColor3=C(180,180,200),Font=Enum.Font.Gotham,TextSize=11,TextXAlignment=Enum.TextXAlignment.Right},it)
	local bk=N("Frame",{Size=UDim2.new(1,-16,0,8),Position=UDim2.new(0,8,0,34),BackgroundColor3=C(20,20,28)},it)R(bk,4)
	local fl=N("Frame",{Size=UDim2.new(0,0,1,0),BackgroundColor3=C(88,101,242)},bk)R(fl,4)down()
	local go,wt,pr,rd,t0=true,true,0,0,os.clock()
	local function sp(p)pr=p tw(fl,.4,{Size=UDim2.new(math.min(p,1),0,1,0)})end
	task.spawn(function()
		local n=0
		while go do
			n=n%3+1 dots.Text=string.rep(".",n)
			local e=os.clock()-t0 tl.Text=string.format("%02d:%04.1f / ~01:00",e//60,e%60)
			if wt then sp(pr+((rd==0 and .3 or .97)-pr)*.2)end
			task.wait(.35)
		end
	end)
	hist[#hist+1]={role="user",text="Objetos: "..scan().."\nPedido: "..txt}
	local errs
	while true do
		local out,e=ai()wt=false
		if not out then
			table.remove(hist)go=false dots.Text="x"
			if e=="DEAD"then dead(txt)else msg("Erro: "..tostring(e))end
			break
		end
		hist[#hist+1]={role="assistant",text=out}
		local intro,st=parse(out)
		if intro~=""and rd==0 then msg(intro)end
		if #st==0 then go=false dots.Text="x"msg("A IA não gerou passos. Tente de novo.")break end
		errs={}
		local b=rd==0 and .3 or pr
		for i,s in ipairs(st)do
			local er=exec(s)for _,x in ipairs(er)do errs[#errs+1]="["..s.n.."] "..x end
			sp(b+(.95-b)*i/#st)msg((#er==0 and"✔ "or"✖ ")..s.n)
		end
		rd+=1
		if #errs>0 and rd<=3 then
			msg("Testadora achou "..#errs.." erro(s). Corrigindo...")
			hist[#hist+1]={role="user",text="Erros:\n"..table.concat(errs,"\n").."\nCorrija com passos novos."}wt=true
		else
			go=false sp(1)dots.Text="ok"msg(#errs==0 and"Pronto! Tudo certo."or"Terminei, mas restaram erros.")break
		end
	end
	go=false busy=false
end
local function send()
	local t=box.Text if t:gsub("%s","")==""then return end
	if busy then msg("Aguarde terminar o pedido atual.")return end
	box.Text=""msg(t,true)task.spawn(run,t)
end
sb.MouseButton1Click:Connect(send)
box.FocusLost:Connect(function(e)if e then send()end end)
msg("Oi! Peça o que quiser que eu crio no mapa.")
end

-- Coloque sua API do Gemini aqui:
ForgeGui({
	Gemini="AQ.Ab8RN6KZKmbYqzrtQ7buX4_TdUwPRCtzROdvf7qZMIihm7yzWw",
	ChatGPT="",Claude="",DeepSeek="",
})
