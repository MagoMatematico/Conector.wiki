            string fileDB = @"F:\bd_Teste.db";

            ConfigurationManager.AppSettings["ConnectionString"] = "Data Source=" + fileDB + ";Version=3;";

            List<SQLiteParameter> p = new List<SQLiteParameter>();

            p.Add(Conector.SQLite.CriaParametro("ID_Tabela", System.Data.DbType.Int32, "0"));
            p.Add(Conector.SQLite.CriaParametro("NOME_Tabela", System.Data.DbType.String, "Teste"));
            p.Add(Conector.SQLite.CriaParametro("DATA_Tabela", System.Data.DbType.DateTime, DateTime.Now));
            p.Add(Conector.SQLite.CriaParametro("BIT_Tabela", System.Data.DbType.Boolean, true));


            if (!File.Exists(fileDB))
                Conector.SQLite.DirectCreateTabel("TB_Tabela", "ID_Tabela", p);

            Conector.SQLite.DirectInsertComand("TB_Tabela", "ID_Tabela", p);

            DataTable tb = Conector.SQLite.DirectSelectComand("TB_Tabela", p, new List<SQLiteParameter>()).Tables[0];

            int ID_Tabela = Conector.Conector.AbreCampo_INT(tb.Rows[0], "ID_Tabela");
            string NOME_Tabela = Conector.Conector.AbreCampo_TEXTO(tb.Rows[0], "NOME_Tabela");
            DateTime DATA_Tabela = DateTime.Parse(Conector.Conector.AbreCampo_TEXTO(tb.Rows[0], "DATA_Tabela"));
            bool BIT_Tabela = Conector.Conector.AbreCampo_INT(tb.Rows[0], "BIT_Tabela") == 1;
