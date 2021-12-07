Welcome to the MyMeds wiki!

Stored Procedures: 
Add to MyMeds - Programmability - Stored Procedures: 

//SelectLoggedInUser

USE [MyMeds]
GO
/****** Object:  StoredProcedure [dbo].[SelectLoggedInUser]    Script Date: 12/7/2021 11:10:02 AM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
-- =============================================
-- Author:		<Author,,Name>
-- Create date: <Create Date,,>
-- Description:	<Description,,>
-- =============================================
ALTER PROCEDURE [dbo].[SelectLoggedInUser] @UserId VARCHAR(50)
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;

    -- Insert statements for procedure here
	SELECT * FROM MyMeds.dbo.Logons WHERE UserId = @UserId
END

//SelectMedicine
USE [MyMeds]
GO
/****** Object:  StoredProcedure [dbo].[SelectMedicine]    Script Date: 12/7/2021 11:13:57 AM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
-- =============================================
-- Author:		<Author,,Name>
-- Create date: <Create Date,,>
-- Description:	<Description,,>
-- =============================================
ALTER PROCEDURE [dbo].[SelectMedicine] @LogonsId Int
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;

    -- Insert statements for procedure here
	SELECT * FROM MyMeds.dbo.Medications WHERE LogonsId = @LogonsId
END

//SelectUser
USE [MyMeds]
GO
/****** Object:  StoredProcedure [dbo].[SelectUser]    Script Date: 12/7/2021 11:14:14 AM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
-- =============================================
-- Author:		<Author,,Name>
-- Create date: <Create Date,,>
-- Description:	<Description,,>
-- =============================================
ALTER PROCEDURE [dbo].[SelectUser] @UserId VARCHAR(50), @Password VARCHAR(18)
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;

    -- Insert statements for procedure here
	SELECT * FROM MyMeds.dbo.Logons WHERE UserId = @UserId AND Password = @Password
END
