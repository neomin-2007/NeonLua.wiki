<html><head></head><body><h1>📡 Eventos Disponíveis — NEON LUA</h1><p>Esta página documenta <strong>todos os eventos atualmente expostos ao ambiente Lua</strong> pelo NEON LUA.</p><p>Cada evento do Bukkit é convertido em uma <strong>tabela Lua</strong> contendo funções seguras e controladas, evitando acesso direto perigoso e mantendo performance previsível.</p><hr><h2>🧠 Conceito Geral</h2><p>Para cada evento:</p><ul><li><p>O NEON LUA cria uma <strong>tabela Lua (<code>event</code>)</strong></p></li><li><p>Essa tabela contém <strong>funções</strong>, não valores estáticos</p></li><li><p>O script deve definir um <strong>handler global</strong> com o nome do evento</p></li></ul><p>Exemplo geral:</p><pre><code class="language-lua">function onPlayerJoin(event)
    local player = event.getPlayer()
end
</code></pre><hr><h2>💬 AsyncPlayerChatEvent</h2><p>Disparado quando um jogador envia uma mensagem no chat.</p><p>⚠️ <strong>Importante:</strong> este evento é <strong>assíncrono</strong>. Evite chamadas pesadas ou operações inseguras.</p><h3>📌 Handler Lua</h3><pre><code class="language-lua">function onAsyncPlayerChat(event)
end
</code></pre><h3>🔧 Funções Disponíveis</h3>
Função | Retorno | Descrição
-- | -- | --
getPlayer() | Player | Jogador que enviou a mensagem
getMessage() | String | Mensagem enviada
getFormat() | String | Formato atual do chat
setCancelled(boolean) | void | Cancela ou permite o evento
isCancelled() | boolean | Verifica se o evento está cancelado
getCurrentMillis() | long | Timestamp atual (System.currentTimeMillis)

<h3>🧪 Exemplo</h3><pre><code class="language-lua">function onPlayerQuit(event)
    event.setQuitMessage("Até a próxima!")
end
</code></pre><hr><h2>🧠 Observações Importantes</h2><ul><li><p>Todos os eventos usam <strong>funções</strong> para acesso aos dados</p></li><li><p>Scripts são executados em <strong>loop sobre scripts carregados</strong></p></li><li><p>Erros em um script <strong>não quebram os outros</strong></p></li><li><p>Eventos assíncronos exigem cuidado com chamadas pesadas</p></li></ul><hr><h2>📚 Próximos Eventos</h2><p>Eventos adicionais podem ser adicionados futuramente, mantendo:</p><ul><li><p>Segurança</p></li><li><p>Performance</p></li><li><p>Compatibilidade estrita com 1.8.9</p></li></ul><p>Consulte sempre esta págin</p></body></html>