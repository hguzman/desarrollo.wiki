## Comando utilizado para consultar información con tabla intermedia

`Information.joins(:users).where.not(user_informations: {user_id: current_user}).where(identificador: params[:topsearch])`