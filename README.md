loadstring([[
local p=game.Players.LocalPlayer
local g=Instance.new("ScreenGui",game.CoreGui) g.Name="ZenitsuSpeedGui"
local f=Instance.new("Frame",g) f.Size=UDim2.new(0,270,0,160) f.Position=UDim2.new(.35,0,.3,0) f.BackgroundColor3=Color3.fromRGB(255,215,0)
local grad=Instance.new("UIGradient",f) grad.Color=ColorSequence.new{ColorSequenceKeypoint.new(0,Color3.fromRGB(255,215,0)),ColorSequenceKeypoint.new(1,Color3.fromRGB(0,0,0))} grad.Rotation=90
local t=Instance.new("TextLabel",f) t.Size=UDim2.new(1,0,0,30) t.BackgroundTransparency=1 t.Text="Sander o Zenitsu Veloz" t.TextColor3=Color3.fromRGB(255,255,0) t.Font=Enum.Font.SourceSansBold t.TextSize=18
local box=Instance.new("TextBox",f) box.Size=UDim2.new(0,220,0,35) box.Position=UDim2.new(.09,0,.35,0) box.PlaceholderText="Digite a Velocidade" box.BackgroundColor3=Color3.fromRGB(40,40,40) box.TextColor3=Color3.new(1,1,1)
local btn=Instance.new("TextButton",f) btn.Size=UDim2.new(0,220,0,35) btn.Position=UDim2.new(.09,0,.65,0) btn.Text="Aplicar Velocidade" btn.BackgroundColor3=Color3.fromRGB(60,60,60) btn.TextColor3=Color3.fromRGB(255,255,0)
btn.MouseButton1Click:Connect(function() local s=tonumber(box.Text) if s and p.Character and p.Character:FindFirstChild("Humanoid") then p.Character.Humanoid.WalkSpeed=s end end)
local toggle=Instance.new("TextButton",g) toggle.Size=UDim2.new(0,120,0,30) toggle.Position=UDim2.new(0,10,0,10) toggle.Text="Fechar/Voltar" toggle.BackgroundColor3=Color3.fromRGB(0,0,0) toggle.TextColor3=Color3.fromRGB(255,215,0)
local v=true toggle.MouseButton1Click:Connect(function() v=not v f.Visible=v end)
]])()
