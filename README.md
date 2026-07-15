local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local executado = false

-- Espera 1 segundo após "Executar" para garantir que o menu do executor fechou
task.wait(1) 

print("[Aoki Auto] Aguardando seu clique real no jogo...")

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    -- Se gameProcessed for true, significa que o clique foi em um botão da interface (UI)
    -- Então nós ignoramos, para não pegar o clique do próprio executor
    if gameProcessed then return end 

    -- Verifica se foi clique/toque e se não foi executado ainda
    if (input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1) and not executado then
        executado = true
        
        print("[Aoki Auto] Clique detectado! Iniciando contagem de 2 segundos...")
        task.wait(2)
        
        -- Lógica de deleção
        local remotes = ReplicatedStorage:FindFirstChild("Remotes")
        if remotes then
            local playerEvents = remotes:FindFirstChild("PlayerEvents")
            if playerEvents then
                playerEvents:Destroy()
                print("[Aoki Auto] Evento PlayerEvents deletado com sucesso!")
            else
                print("[Aoki Auto] Evento PlayerEvents não encontrado.")
            end
        else
            print("[Aoki Auto] Pasta Remotes não encontrada.")
        end
    end
end)
