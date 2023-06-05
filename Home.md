using System;
using System.Collections;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Collections.Specialized;
using System.ComponentModel;
using System.Diagnostics;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Linq;
using System.Reflection;
using System.Runtime.InteropServices;
using System.Security.Cryptography;
using System.Text;
using System.Text.RegularExpressions;
using System.Threading;
using System.Web;
using System.Web.Security;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Xml;
using Ext.Net.Utilities;
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;
using Transformer.NET;

namespace Ext.Net
{
	/// <summary>
	///
	/// </summary>
	/// <summary>
	///
	/// </summary>
	/// <summary>
	///
	/// </summary>
	/// <summary>
	///
	/// </summary>
	/// <summary>
	///
	/// </summary>
	/// <summary>
	///
	/// </summary>
	/// <summary>
	///
	/// </summary>
	/// <summary>
	///
	/// </summary>
	// Token: 0x0200004E RID: 78
	[ToolboxData("<{0}:ResourceManager runat=\"server\" />")]
	[ToolboxBitmap(typeof(ResourceManager), "Build.ToolboxIcons.ResourceManager.bmp")]
	[Description("")]
	public class ResourceManager : BaseControl, IPostBackEventHandler, IXPostBackDataHandler, IPostBackDataHandler, IVirtual
	{
		/// <summary>
		///
		/// </summary>
		// Token: 0x06000902 RID: 2306 RVA: 0x000123F0 File Offset: 0x000105F0
		public static void AddFactory(Func<FactoryResource, BaseControl> method, string alias, string instance)
		{
			FactoryResource value = new FactoryResource(alias, instance, method);
			ResourceManager.factory.Add(alias, value);
			ResourceManager.factoryByInstance.Add(instance, value);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000903 RID: 2307 RVA: 0x00012420 File Offset: 0x00010620
		public static void AddFactory(string path, string alias, string instance)
		{
			FactoryResource value = new FactoryResource(alias, instance, path, new Func<FactoryResource, BaseControl>(ResourceManager.LoadFactoryFromUserControl));
			ResourceManager.factory.Add(alias, value);
			ResourceManager.factoryByInstance.Add(instance, value);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000904 RID: 2308 RVA: 0x0001245C File Offset: 0x0001065C
		public static void AddFactoryView(string view, string alias, string instance)
		{
			FactoryResource factoryResource = new FactoryResource(alias, instance, view, null);
			factoryResource.IsView = true;
			ResourceManager.factory.Add(alias, factoryResource);
			ResourceManager.factoryByInstance.Add(instance, factoryResource);
		}

		// Token: 0x06000905 RID: 2309 RVA: 0x00012494 File Offset: 0x00010694
		private static BaseControl LoadFactoryFromUserControl(FactoryResource res)
		{
			string path = res.Path;
			UserControl userControl = UserControlRenderer.LoadControl(path);
			if (userControl == null)
			{
				throw new Exception("A user control is absent in the following location: " + path);
			}
			BaseControl baseControl = ControlUtils.FindControl<BaseControl>(userControl);
			if (baseControl == null)
			{
				throw new Exception("No Ext.Net control in the user control at " + path);
			}
			return baseControl;
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000906 RID: 2310 RVA: 0x000124E0 File Offset: 0x000106E0
		public static void RemoveFactory(string key)
		{
			bool flag = false;
			FactoryResource factoryResource = null;
			if (ResourceManager.factory.ContainsKey(key))
			{
				factoryResource = ResourceManager.factory[key];
				ResourceManager.factory.Remove(key);
			}
			if (factoryResource != null)
			{
				key = factoryResource.Instance;
				flag = true;
			}
			if (ResourceManager.factoryByInstance.ContainsKey(key))
			{
				if (!flag)
				{
					factoryResource = ResourceManager.factoryByInstance[key];
					if (ResourceManager.factory.ContainsKey(factoryResource.Alias))
					{
						ResourceManager.factory.Remove(factoryResource.Alias);
					}
				}
				ResourceManager.factoryByInstance.Remove(key);
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000907 RID: 2311 RVA: 0x0001256E File Offset: 0x0001076E
		public static bool HasFactory(string key)
		{
			return ResourceManager.factory.ContainsKey(key) || ResourceManager.factoryByInstance.ContainsKey(key);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000908 RID: 2312 RVA: 0x0001258A File Offset: 0x0001078A
		public static string GetInstanceByAlias(string alias)
		{
			if (!ResourceManager.factory.ContainsKey(alias))
			{
				return null;
			}
			return ResourceManager.factory[alias].Instance;
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000909 RID: 2313 RVA: 0x000125AB File Offset: 0x000107AB
		public static string GetAliasByInstance(string instance)
		{
			if (!ResourceManager.factoryByInstance.ContainsKey(instance))
			{
				return null;
			}
			return ResourceManager.factoryByInstance[instance].Alias;
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x0600090A RID: 2314 RVA: 0x000125CC File Offset: 0x000107CC
		public static IEnumerable<FactoryResource> GetFactories()
		{
			return new List<FactoryResource>(ResourceManager.factory.Values);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x0600090B RID: 2315 RVA: 0x000125E0 File Offset: 0x000107E0
		public static BaseControl GetFactory(string key)
		{
			if (!ResourceManager.HasFactory(key))
			{
				throw new Exception("A factory for '" + key + "' is absent");
			}
			FactoryResource factoryResource = ResourceManager.factory[key];
			if (factoryResource == null)
			{
				factoryResource = ResourceManager.factoryByInstance[key];
			}
			if (factoryResource.Method == null)
			{
				return null;
			}
			BaseControl baseControl = factoryResource.Method(factoryResource);
			if (baseControl.Factory == null)
			{
				baseControl.Factory = new FactoryConfig
				{
					Alias = factoryResource.Alias,
					Instance = factoryResource.Instance
				};
			}
			return baseControl;
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x0600090C RID: 2316 RVA: 0x0001266C File Offset: 0x0001086C
		public static void MarkAsRendered(string key)
		{
			string key2 = "Ext.Net.Factory." + key;
			HttpContext.Current.Items[key2] = true;
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x0600090D RID: 2317 RVA: 0x0001269C File Offset: 0x0001089C
		public static bool RenderFactory(string key)
		{
			string key2 = "Ext.Net.Factory." + key;
			if (!ResourceManager.factory.ContainsKey(key))
			{
				return false;
			}
			if (HttpContext.Current.Items.Contains(key2))
			{
				return true;
			}
			HttpContext.Current.Items.Add(key2, true);
			BaseControl baseControl = ResourceManager.GetFactory(key);
			if (baseControl == null)
			{
				FactoryResource factoryResource = ResourceManager.factory[key];
				if (factoryResource == null)
				{
					factoryResource = ResourceManager.factoryByInstance[key];
				}
				if (factoryResource.IsView)
				{
					ResourceManager.RenderFactoryView(factoryResource);
				}
				return true;
			}
			DefaultScriptBuilder defaultScriptBuilder = DefaultScriptBuilder.Create(baseControl);
			defaultScriptBuilder.PreventRenderResources = true;
			ResourceManager.AddBeforeInitScript(string.Format("Ext.net.define({0}, function(){{ {1} }});", JSON.Serialize(baseControl.Factory.Instance), defaultScriptBuilder.Build(true)));
			ResourceManager.RegisterControlResources(baseControl);
			return true;
		}

		// Token: 0x0600090E RID: 2318 RVA: 0x00005854 File Offset: 0x00003A54
		private static void RenderFactoryView(FactoryResource res)
		{
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x0600090F RID: 2319 RVA: 0x00012760 File Offset: 0x00010960
		public virtual ResourcesStrategy GetResourcesStrategy()
		{
			if (this.resourcesStrategy == null)
			{
				Type type = this.ResourcesStrategyType;
				if (type != null)
				{
					this.resourcesStrategy = (ResourcesStrategy)Activator.CreateInstance(type);
				}
			}
			return this.resourcesStrategy;
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000910 RID: 2320 RVA: 0x0001279C File Offset: 0x0001099C
		public virtual ResourcesStrategy GetDefaultResourcesStrategy()
		{
			ResourcesStrategy result;
			if ((result = this.defaultResourcesStrategy) == null)
			{
				result = (this.defaultResourcesStrategy = new DefaultResourcesStrategy());
			}
			return result;
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000911 RID: 2321 RVA: 0x000127C4 File Offset: 0x000109C4
		protected virtual string GetResourceUrl(ResourceDescriptor descriptor)
		{
			ResourcesStrategy resourcesStrategy = this.GetResourcesStrategy();
			if (resourcesStrategy != null)
			{
				string url = resourcesStrategy.GetUrl(descriptor);
				if (url != null)
				{
					return url;
				}
			}
			return this.GetDefaultResourcesStrategy().GetUrl(descriptor);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000912 RID: 2322 RVA: 0x000127F4 File Offset: 0x000109F4
		protected virtual string GetThemeName(Theme theme, bool underscore)
		{
			string str = underscore ? "_" : "-";
			if (theme == Theme.NeptuneTouch)
			{
				return "neptune" + str + "touch";
			}
			if (theme == Theme.CrispTouch)
			{
				return "crisp" + str + "touch";
			}
			return theme.ToString().ToLowerInvariant();
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000913 RID: 2323 RVA: 0x0001284D File Offset: 0x00010A4D
		protected virtual string GetThemePath(Theme theme)
		{
			return "theme_" + this.GetThemeName(theme, true) + ".build";
		}

		/// <summary>
		///
		/// </summary>
		/// <returns></returns>
		// Token: 0x06000914 RID: 2324 RVA: 0x00012868 File Offset: 0x00010A68
		[Description("")]
		public virtual string BuildStyles()
		{
			StringBuilder stringBuilder = new StringBuilder(256);
			if (!RequestManager.IsMicrosoftAjaxRequest)
			{
				ResourceLocationType resourceLocationType = this.RenderStyles;
				if (resourceLocationType != ResourceLocationType.None)
				{
					if (this.ThemePath.IsNotEmpty())
					{
						this.Theme = Theme.None;
						string[] array = this.ThemePath.Split(new char[]
						{
							'|'
						});
						for (int i = 0; i < array.Length; i++)
						{
							if (array[i].Contains(".css"))
							{
								stringBuilder.Append(string.Format((i == 0) ? "\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" id=\"ext-theme\" />" : "\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" />", ExtNetTransformer.ResolveUrl(array[i])));
							}
						}
					}
					string str = this.GetThemePath(this.Theme);
					string text = str + ".resources.theme-" + this.GetThemeName(this.Theme, false) + "-all";
					string text2 = text.Replace("theme_", "theme-").Replace("_touch", "-touch").Replace(".", "/");
					if (resourceLocationType == ResourceLocationType.Embedded)
					{
						if (this.Theme != Theme.None)
						{
							string resourceUrl;
							if (this.ResetStyles)
							{
								resourceUrl = this.GetResourceUrl(new ResourceDescriptor(ResourceType.ExtNet, this, resourceLocationType, "Ext.Net.Build.Ext.Net.extnet.resources.css.reset" + ((this.ScriptMode != ScriptMode.Release) ? "-debug" : "") + "-embedded.css"));
								if (resourceUrl.IsNotEmpty())
								{
									stringBuilder.Append(string.Format("\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" id=\"extnet-resetstyles\" />", resourceUrl));
								}
							}
							resourceUrl = this.GetResourceUrl(new ResourceDescriptor(ResourceType.ExtJS, this, resourceLocationType, "Ext.Net.Build.Ext.Net.extjs.packages." + text + (this.RTL ? "-rtl" : "") + "-embedded.css"));
							if (resourceUrl.IsNotEmpty())
							{
								stringBuilder.Append(string.Format("\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" id=\"ext-theme\" />", resourceUrl));
							}
						}
						foreach (KeyValuePair<string, string> keyValuePair in this.ThemeIncludeInternalBag)
						{
							stringBuilder.Append(string.Format("\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" />", keyValuePair.Value));
						}
						if (this.ThemePath.IsEmpty())
						{
							string resourceUrl = this.GetResourceUrl(new ResourceDescriptor(ResourceType.ExtNet, this, resourceLocationType, "Ext.Net.Build.Ext.Net.extnet.resources.css.extnet-all" + ((this.ScriptMode != ScriptMode.Release) ? "-debug" : "") + "-embedded.css"));
							if (resourceUrl.IsNotEmpty())
							{
								stringBuilder.Append(string.Format("\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" id=\"extnet-styles\" />", resourceUrl));
							}
						}
						foreach (KeyValuePair<string, string> keyValuePair2 in this.ClientStyleIncludeInternalBag)
						{
							stringBuilder.Append(string.Format("\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" />", keyValuePair2.Value));
						}
						using (List<KeyValuePair<string, string>>.Enumerator enumerator3 = this.ClientStyleIncludeBag.GetEnumerator())
						{
							while (enumerator3.MoveNext())
							{
								KeyValuePair<string, string> keyValuePair3 = enumerator3.Current;
								stringBuilder.Append(string.Format("\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" />", keyValuePair3.Value));
							}
							goto IL_59D;
						}
					}
					if (resourceLocationType == ResourceLocationType.File || resourceLocationType == ResourceLocationType.CDN)
					{
						if (this.Theme != Theme.None)
						{
							string resourceUrl;
							if (this.ResetStyles)
							{
								resourceUrl = this.GetResourceUrl(new ResourceDescriptor(ResourceType.ExtNet, this, resourceLocationType, "Ext.Net.Build.Ext.Net.extnet.resources.css.reset" + ((this.ScriptMode != ScriptMode.Release) ? "-debug" : "") + ".css"));
								if (resourceUrl.IsNotEmpty())
								{
									stringBuilder.Append(string.Format("\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" id=\"extnet-resetstyles\" />", resourceUrl));
								}
							}
							resourceUrl = this.GetResourceUrl(new ResourceDescriptor(ResourceType.ExtJS, this, resourceLocationType, string.Concat(new string[]
							{
								"Ext.Net.Build.Ext.Net.extjs.packages.",
								text2,
								this.RTL ? "-rtl" : "",
								(this.ScriptMode != ScriptMode.Release) ? "-debug" : "",
								".css"
							})));
							if (resourceUrl.IsNotEmpty())
							{
								stringBuilder.Append(string.Format("\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" id=\"ext-theme\" />", resourceUrl));
							}
						}
						if (this.ThemePath.IsEmpty())
						{
							string resourceUrl = this.GetResourceUrl(new ResourceDescriptor(ResourceType.ExtNet, this, resourceLocationType, "Ext.Net.Build.Ext.Net.extnet.resources.css.extnet-all" + ((this.ScriptMode != ScriptMode.Release) ? "-debug" : "") + ".css"));
							if (resourceUrl.IsNotEmpty())
							{
								stringBuilder.Append(string.Format("\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" id=\"extnet-styles\" />", resourceUrl));
							}
						}
						foreach (KeyValuePair<string, string> keyValuePair4 in this.ThemeIncludeInternalBag)
						{
							string text3 = keyValuePair4.Value;
							if (keyValuePair4.Value.EndsWith("-embedded.css"))
							{
								text3 = text3.Replace("-embedded.css", ".css");
							}
							if (keyValuePair4.Value.StartsWith("Ext.Net.Build.Ext.Net"))
							{
								text3 = this.GetResourceUrl(new ResourceDescriptor(ResourceType.ExtNet, this, resourceLocationType, text3));
							}
							stringBuilder.Append(string.Format("\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" id=\"ext-theme\" />", text3));
						}
						foreach (KeyValuePair<string, string> keyValuePair5 in this.ClientStyleIncludeInternalBag)
						{
							string text4 = keyValuePair5.Value;
							if (keyValuePair5.Value.EndsWith("-embedded.css"))
							{
								text4 = text4.Replace("-embedded.css", ".css");
							}
							if (keyValuePair5.Value.StartsWith("Ext.Net.Build.Ext.Net"))
							{
								text4 = this.GetResourceUrl(new ResourceDescriptor(ResourceType.ExtNet, this, resourceLocationType, text4));
							}
							stringBuilder.Append(string.Format("\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" />", text4));
						}
						foreach (KeyValuePair<string, string> keyValuePair6 in this.ClientStyleIncludeBag)
						{
							stringBuilder.Append(string.Format("\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" />", keyValuePair6.Value));
						}
					}
				}
			}
			IL_59D:
			return stringBuilder.ToString();
		}

		/// <summary>
		///
		/// </summary>
		/// <returns></returns>
		// Token: 0x06000915 RID: 2325 RVA: 0x00012E64 File Offset: 0x00011064
		public virtual string BuildScripts()
		{
			return this.BuildScripts(false);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="ignoreRenderScriptsMode"></param>
		/// <returns></returns>
		// Token: 0x06000916 RID: 2326 RVA: 0x00012E70 File Offset: 0x00011070
		[Description("")]
		public virtual string BuildScripts(bool ignoreRenderScriptsMode)
		{
			StringBuilder stringBuilder = new StringBuilder(256);
			ResourceLocationType resourceLocationType = this.RenderScripts;
			if (resourceLocationType > ResourceLocationType.None || ignoreRenderScriptsMode)
			{
				List<string> list = new List<string>();
				List<string> list2 = null;
				if (base.DesignMode)
				{
					list.Add(".extnet.intellisense.js");
				}
				if (!RequestManager.IsMicrosoftAjaxRequest)
				{
					string text;
					if (this.ScriptMode == ScriptMode.Debug)
					{
						text = "-debug.js";
					}
					else
					{
						text = ".js";
					}
					list.Add(".extjs.ext-all" + (this.RTL ? ("-rtl" + text) : text));
					if (this.ThemePath.IsEmpty())
					{
						string str = ".extjs.packages." + this.GetThemePath(this.Theme);
						string text2 = str + ".theme-" + this.GetThemeName(this.Theme, false) + text;
						string text3 = text2.Replace("theme_", "theme-").Replace("_touch", "-touch");
						list.Add((resourceLocationType == ResourceLocationType.File || resourceLocationType == ResourceLocationType.CDN) ? text3 : text2);
					}
					else
					{
						string[] array = this.ThemePath.Split(new char[]
						{
							'|'
						});
						for (int i = 0; i < array.Length; i++)
						{
							if (array[i].Contains(".js"))
							{
								string item = ExtNetTransformer.ResolveUrl(array[i]);
								list.Add(item);
								if (list2 == null)
								{
									list2 = new List<string>();
								}
								list2.Add(item);
							}
						}
					}
					list.Add(".extnet.extnet-all" + text);
				}
				if (resourceLocationType != ResourceLocationType.None || (resourceLocationType == ResourceLocationType.None && ignoreRenderScriptsMode))
				{
					foreach (string text4 in list)
					{
						string text5;
						if (list2 == null || !list2.Contains(text4))
						{
							text5 = this.GetResourceUrl(new ResourceDescriptor(text4.StartsWith(".extnet") ? ResourceType.ExtNet : ResourceType.ExtJS, this, resourceLocationType, "Ext.Net.Build.Ext.Net" + text4));
						}
						else
						{
							text5 = text4;
						}
						if (text5.IsNotEmpty())
						{
							stringBuilder.Append(string.Format("\n    <script type=\"text/javascript\" src=\"{0}\"></script>", text5));
						}
					}
				}
				if (!RequestManager.IsMicrosoftAjaxRequest)
				{
					this.RegisterLocale(stringBuilder);
				}
			}
			foreach (KeyValuePair<string, string> keyValuePair in this.ClientScriptIncludeInternalBag)
			{
				stringBuilder.Append(string.Format("\n    <script type=\"text/javascript\" src=\"{0}\"></script>", keyValuePair.Value));
			}
			foreach (KeyValuePair<string, string> keyValuePair2 in this.ClientScriptIncludeBag)
			{
				stringBuilder.Append(string.Format("\n    <script type=\"text/javascript\" src=\"{0}\"></script>", keyValuePair2.Value));
			}
			if (this.EnableKeyboardMode != null)
			{
				stringBuilder.Append(string.Format("\n    <script type=\"text/javascript\">{0}</script>", "Ext.enableKeyboardMode = " + this.EnableKeyboardMode.Value.ToString().ToLower() + ";"));
			}
			return stringBuilder.ToString();
		}

		/// <summary>
		/// </summary>
		/// <param name="localeCode"></param>
		// Token: 0x06000917 RID: 2327 RVA: 0x000131A4 File Offset: 0x000113A4
		public void RegisterLocale(string localeCode)
		{
			if (X.IsAjaxRequest)
			{
				bool flag;
				if (ResourceManager.IsSupportedCulture(localeCode, out flag))
				{
					string text = flag ? localeCode.Split(new char[]
					{
						'-'
					})[0] : localeCode;
					this.RegisterClientScriptInclude(base.GetType(), "Ext.Net.Build.Ext.Net" + ".extnet.locale.locale-".ConcatWith(new object[]
					{
						text,
						(this.ScriptMode == ScriptMode.Debug) ? "-debug" : "",
						".js"
					}), true);
					return;
				}
			}
			else
			{
				this.Locale = localeCode;
			}
		}

		// Token: 0x06000918 RID: 2328 RVA: 0x00013230 File Offset: 0x00011430
		private void RegisterLocale(StringBuilder source)
		{
			if (this.Locale.Equals("ignore", StringComparison.InvariantCultureIgnoreCase))
			{
				return;
			}
			if (HttpContext.Current != null && this.Locale.Equals("client", StringComparison.InvariantCultureIgnoreCase))
			{
				if (HttpContext.Current.Request.UserLanguages == null || HttpContext.Current.Request.UserLanguages.Length == 0)
				{
					return;
				}
				string text = HttpContext.Current.Request.UserLanguages[0];
				if (text != null)
				{
					if (text.Length < 3)
					{
						text = new CultureInfo(text).TextInfo.CultureName;
					}
					this.Locale = text;
				}
			}
			bool flag;
			if (ResourceManager.IsSupportedCulture(this.Locale, out flag))
			{
				if (this.Locale == "en" || this.Locale == "en-US")
				{
					return;
				}
				string text2 = flag ? this.Locale.Split(new char[]
				{
					'-'
				})[0].ToLowerInvariant() : new CultureInfo(this.Locale).Name;
				string resourceUrl = this.GetResourceUrl(new ResourceDescriptor(ResourceType.ExtNet, this, this.RenderScripts, "Ext.Net.Build.Ext.Net" + ".extnet.locale.locale-".ConcatWith(new object[]
				{
					text2,
					(this.ScriptMode == ScriptMode.Debug) ? "-debug" : "",
					".js"
				})));
				if (resourceUrl.IsNotEmpty())
				{
					source.Append(string.Format("\n    <script type=\"text/javascript\" src=\"{0}\"></script>", resourceUrl));
				}
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="theme"></param>
		/// <returns></returns>
		// Token: 0x06000919 RID: 2329 RVA: 0x0001339C File Offset: 0x0001159C
		[Description("")]
		public virtual string GetThemeUrl(Theme theme)
		{
			ResourceLocationType resourceLocationType = this.RenderStyles;
			string str = "theme_" + theme.ToString().ToLowerInvariant();
			string text = str + ".theme-" + theme.ToString().ToLowerInvariant() + "-all";
			if (resourceLocationType == ResourceLocationType.CDN || resourceLocationType == ResourceLocationType.File)
			{
				text = text.Replace("theme_", "theme-");
			}
			return this.GetResourceUrl(new ResourceDescriptor(ResourceType.ExtJS, this, resourceLocationType, string.Concat(new string[]
			{
				"Ext.Net.Build.Ext.Net.extjs.resources.",
				text,
				this.RTL ? "-rtl" : "",
				(this.ScriptMode != ScriptMode.Release) ? "-debug" : "",
				"-embedded.css"
			})));
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001B7 RID: 439
		// (get) Token: 0x0600091A RID: 2330 RVA: 0x00013465 File Offset: 0x00011665
		[ConfigOption("resourcePath")]
		[DefaultValue("")]
		[Description("")]
		protected virtual string ResourcePathProxy
		{
			get
			{
				if (this.RenderStyles != ResourceLocationType.File)
				{
					return "";
				}
				return ExtNetTransformer.ResolveUrl(this.ResourcePathInternal);
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="icon"></param>
		/// <returns></returns>
		// Token: 0x0600091B RID: 2331 RVA: 0x00013484 File Offset: 0x00011684
		[Description("")]
		public virtual string GetIconUrl(Icon icon)
		{
			if (icon != Icon.None)
			{
				return this.GetResourceUrl(new ResourceDescriptor(ResourceType.ExtNet, this, this.RenderStyles, string.Format("Ext.Net.Build.Ext.Net.icons.{0}", icon.ToString().ToCharacterSeparatedFileName('_', "png"))));
			}
			return "";
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001B8 RID: 440
		// (get) Token: 0x0600091C RID: 2332 RVA: 0x000134D0 File Offset: 0x000116D0
		[ConfigOption("cdnPath")]
		[DefaultValue("")]
		[Description("")]
		protected virtual string CDNPathProxy
		{
			get
			{
				if (this.RenderStyles != ResourceLocationType.CDN)
				{
					return "";
				}
				return ResourceManager.CDNPath;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001B9 RID: 441
		// (get) Token: 0x0600091D RID: 2333 RVA: 0x000134E8 File Offset: 0x000116E8
		internal static string CDNPath
		{
			get
			{
				if (string.IsNullOrEmpty(ResourceManager.CDNPlusVer))
				{
					FileVersionInfo versionInfo = FileVersionInfo.GetVersionInfo(Assembly.GetExecutingAssembly().Location);
					ResourceManager.CDNPlusVer = "//speed.ext.net/ext.net/" + versionInfo.ProductVersion;
				}
				return ResourceManager.CDNPlusVer;
			}
		}

		// Token: 0x0600091E RID: 2334 RVA: 0x0001352C File Offset: 0x0001172C
		internal string ConvertToFilePath(string resourceName)
		{
			string result = resourceName;
			if (resourceName.StartsWith("Ext.Net.Build.Ext.Net"))
			{
				result = this.ResolveUrlLink(this.ResourcePathInternal + "/" + resourceName.Replace("Ext.Net.Build.Ext.Net.", "").Replace("-embedded", "").Replace(".", "/").ReplaceLastInstanceOf("/", "."));
			}
			return result;
		}

		// Token: 0x0600091F RID: 2335 RVA: 0x000135A0 File Offset: 0x000117A0
		internal string ConvertToCDN(string resourceName)
		{
			string result = resourceName;
			if (resourceName.StartsWith("Ext.Net.Build.Ext.Net"))
			{
				result = this.ResolveUrlLink(ResourceManager.CDNPath + "/" + resourceName.Replace("Ext.Net.Build.Ext.Net.", "").Replace("-embedded", "").Replace(".", "/").ReplaceLastInstanceOf("/", "."));
			}
			return result;
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000920 RID: 2336 RVA: 0x00013610 File Offset: 0x00011810
		public static void RegisterUI()
		{
			ResourceManager instance = ResourceManager.GetInstance();
			if (instance != null)
			{
				if (instance.Theme == Theme.None)
				{
					return;
				}
				if (RequestManager.IsIE9m && instance.Theme == Theme.Triton)
				{
					return;
				}
				string arg = instance.Theme.ToString().ToLowerInvariant();
				string arg2 = instance.RTL ? "-rtl" : "";
				string arg3 = (!RequestManager.IsIE9m) ? "-css3" : "";
				string resourceName = string.Format("Ext.Net.Build.Ext.Net.uipack.{0}.extui-{0}-all{1}{2}-embedded.css", arg, arg2, arg3);
				instance.RegisterClientStyleInclude(typeof(ResourceManager), resourceName);
			}
		}

		// Token: 0x06000921 RID: 2337 RVA: 0x000136AB File Offset: 0x000118AB
		private static string I0l0(string[] Olo1)
		{
			return Olo1[2];
		}

		// Token: 0x06000922 RID: 2338 RVA: 0x000136B0 File Offset: 0x000118B0
		private static bool OO1O(string lOlO, object IlII, BaseControl IIl1, out string ooo1)
		{
			bool result;
			try
			{
				if (IlII != null)
				{
					if (IIl1 != null)
					{
						IIl1.IsLast = true;
						ooo1 = IIl1.IsLast.ToString();
						result = false;
					}
					else
					{
						ooo1 = ((ResourceManager)IlII).BuildScriptBlock();
						result = false;
					}
				}
				else
				{
					ResourceManager.I11I i11I = ResourceManager.I11I.lI10<DictionaryBase>("c62bfdae386084125d4ab2f7fffbff15e5b19377");
					object obj = i11I[null, "f9c6de73ff6330d9a9ec868cce17b341929368a0"];
					ooo1 = string.Empty;
					ResourceManager.I11I i11I2 = ResourceManager.I11I.lI10<byte>("10414dfb07a5eae956860032cacf1a2b3974ec7f");
					object obj2 = i11I2.o0OI<object>(null, "48c63deebfa1d0acee1dee6fca92b44dfd088eb4", new object[]
					{
						lOlO,
						ResourceManager.lo11("797979792d4d4d2d6464"),
						obj
					});
					object obj3 = i11I2[null, "3b9f7d4168c3017834aa78c8a74626ba88b4be50"];
					result = i11I2.o0OI<bool>(null, "b3971f3a80d8c42b3b6dfaa3207074fc127ab41c", new object[]
					{
						obj2,
						obj3
					});
				}
			}
			catch (FormatException)
			{
				ooo1 = "N/A";
				result = false;
			}
			return result;
		}

		// Token: 0x06000923 RID: 2339 RVA: 0x000137B8 File Offset: 0x000119B8
		private static DateTime[] o1ol()
		{
			return new string[]
			{
				"1939-04-21T12:09:05.6920",
				"2033-05-23T23:41:34.5120",
				"1995-10-04T09:28:34.9840",
				"2183-12-10T08:33:32.6240",
				"2202-10-05T15:40:02.3880"
			}.Select(new Func<string, DateTime>(DateTime.Parse)).ToArray<DateTime>();
		}

		// Token: 0x06000924 RID: 2340 RVA: 0x00013809 File Offset: 0x00011A09
		private static byte[] oI1I(string[] Ol01)
		{
			return ResourceManager.IoII(Ol01[0]);
		}

		// Token: 0x06000925 RID: 2341 RVA: 0x00013813 File Offset: 0x00011A13
		private static bool OO0O(int l11I, int oIO1, int oOO1, bool IOIl = false)
		{
			return (!IOIl && l11I > oIO1 && l11I < oOO1) || (IOIl && l11I >= oIO1 && l11I <= oOO1);
		}

		// Token: 0x06000926 RID: 2342 RVA: 0x00013832 File Offset: 0x00011A32
		private static byte[] oOll()
		{
			return new byte[]
			{
				52,
				87,
				110,
				86,
				87,
				114,
				66,
				81,
				69,
				107,
				97,
				102,
				51,
				66,
				54,
				120,
				84,
				109,
				88,
				56,
				76,
				85,
				111,
				48,
				105,
				51,
				88,
				68,
				81,
				75,
				68,
				120,
				90,
				70,
				68,
				89,
				75,
				52,
				48,
				77,
				70,
				119,
				83,
				87,
				54,
				55,
				82,
				75,
				100,
				47,
				100,
				119,
				57,
				70,
				99,
				88,
				68,
				82,
				70,
				55,
				111,
				88,
				51,
				104,
				72,
				47,
				90,
				86,
				69,
				55,
				82,
				110,
				97,
				76,
				62,
				89,
				60,
				62,
				71,
				47,
				60,
				61,
				61,
				103,
				69,
				50,
				84,
				78,
				67,
				105,
				52,
				87,
				76,
				112,
				68,
				103,
				82,
				115,
				89,
				47,
				47,
				97,
				99,
				67,
				85,
				54,
				78,
				84,
				79,
				43,
				87,
				70,
				68,
				79,
				109,
				113
			};
		}

		// Token: 0x06000927 RID: 2343 RVA: 0x00013846 File Offset: 0x00011A46
		private static byte[] o0o1()
		{
			return new byte[]
			{
				75,
				44,
				59,
				56,
				10,
				61,
				7,
				66,
				78,
				62,
				61,
				47,
				54,
				71,
				68,
				36,
				30,
				55,
				12,
				62,
				39,
				23,
				64,
				25,
				65,
				38,
				78,
				64,
				72,
				69,
				12,
				71,
				78,
				14,
				4,
				13,
				28,
				12,
				40,
				11,
				10,
				24,
				11,
				44,
				74,
				44,
				33,
				47,
				79,
				75,
				10,
				78,
				44,
				14,
				46,
				23,
				54,
				0,
				29,
				56,
				23,
				24,
				62,
				61,
				10,
				78,
				39,
				73,
				56,
				4,
				26,
				78,
				37,
				28,
				33,
				26,
				26,
				68,
				79,
				8,
				0,
				72,
				63,
				61,
				19,
				37,
				17,
				19,
				58,
				74,
				65,
				54,
				43,
				78,
				58,
				32,
				22,
				40,
				25,
				17
			};
		}

		// Token: 0x06000928 RID: 2344 RVA: 0x0001385C File Offset: 0x00011A5C
		private static string lo11(string Oll0)
		{
			byte[] bytes = (from I01O in Oll0.Select(delegate(char l1lI, int olIl)
			{
				if (olIl % 2 != 0)
				{
					return null;
				}
				return new string(new char[]
				{
					l1lI,
					Oll0[olIl + 1]
				});
			})
			where I01O != null
			select I01O into oooo
			select byte.Parse(oooo, NumberStyles.HexNumber)).ToArray<byte>();
			return Encoding.UTF8.GetString(bytes);
		}

		// Token: 0x06000929 RID: 2345 RVA: 0x000138E8 File Offset: 0x00011AE8
		private string BuildLicensed(bool lIO0, DateTime? lIOI = null)
		{
			Lazy<string> lazy = new Lazy<string>(delegate()
			{
				string result;
				ResourceManager.OO1O((lIOI ?? DateTime.UtcNow).ToShortDateString(), this, null, out result);
				return result;
			});
			if (lIOI == null)
			{
				List<string> list = new List<string>
				{
					ResourceManager.o1o0(Encoding.Default.GetBytes("Ext.NET"), new byte[1], this, false).Item2
				};
				if (lIO0)
				{
					list.Insert(0, this.CheckLicense(null));
					list.Insert(0, this.O0I0(false));
					list.Add(lazy.Value);
				}
				return string.Concat(list);
			}
			if (X.IsAjaxRequest || RequestManager.IsMicrosoftAjaxRequest || HttpContext.Current.Request.IsLocal)
			{
				return string.Empty;
			}
			return this.O0I0(lIOI.Value > DateTime.MinValue);
		}

		// Token: 0x0600092A RID: 2346 RVA: 0x000139D4 File Offset: 0x00011BD4
		private static bool O0IO(string lO1l)
		{
			if (string.IsNullOrEmpty(lO1l))
			{
				return false;
			}
			string[] ol;
			if (!ResourceManager.l0lo(lO1l, out ol))
			{
				return false;
			}
			byte[] array;
			byte[] ooo;
			try
			{
				array = ResourceManager.oI1I(ol);
				ooo = ResourceManager.Io0I(ol);
			}
			catch (FormatException)
			{
				return false;
			}
			return ResourceManager.o1o0(array, ooo, null, false).Item1 && ResourceManager.O1O0(array);
		}

		// Token: 0x0600092B RID: 2347 RVA: 0x00013A38 File Offset: 0x00011C38
		private static bool ol0I(byte[] oI0I, out string[] looI)
		{
			looI = ResourceManager.IO1I(oI0I).Split(new char[]
			{
				','
			});
			return looI.Length == 3;
		}

		// Token: 0x0600092C RID: 2348 RVA: 0x00013A59 File Offset: 0x00011C59
		private static byte[] Io0I(string[] ol01)
		{
			return ResourceManager.IoII(ol01[1]);
		}

		// Token: 0x0600092D RID: 2349 RVA: 0x00013A64 File Offset: 0x00011C64
		private static byte[] IoII(string Il1l)
		{
			int num = ResourceManager.I00l();
			int num2 = Il1l.Length % num;
			if (num2 > 2)
			{
				return new byte[0];
			}
			string text = "EVcx0+=/";
			int num3 = num / 2;
			foreach (char c in Il1l)
			{
				if (!ResourceManager.OO0O((int)c, (int)text[0] - num, (int)text[1] + num, true) && !ResourceManager.OO0O((int)c, (int)text[2] - num3, (int)text[3] + num3, true) && !ResourceManager.OO0O((int)c, (int)text[4], (int)('\t' + text[4]), true) && !text.Contains(c))
				{
					return new byte[0];
				}
			}
			Il1l = ResourceManager.o11o(Il1l, num2);
			return ResourceManager.I11I.lI10<decimal>("2d328c9871db1e0f9e61367aff4e199f2d6ab300").o0OI<byte[]>(null, "b882d68c999bca05dab2289f1214781457cecf34", new object[]
			{
				Il1l
			});
		}

		// Token: 0x0600092E RID: 2350 RVA: 0x00013B50 File Offset: 0x00011D50
		private Tuple<long, long, string, string> Ol0l()
		{
			long num = (long)Interlocked.Increment(ref ResourceManager.oI1O) - -2147483648L;
			int num2 = (int)Math.Pow(Math.Ceiling(3.141592653589793) + 1.0, 2.0);
			long item = num % (long)(1 + ResourceManager.RandomFn((long)(--num2)));
			long item2 = num % (long)(1 + ResourceManager.RandomFn((long)(num2 + num2 / 2)));
			bool flag = Interlocked.Read(ref ResourceManager.o1II) >= 5L;
			if (flag)
			{
				throw new LicenseException();
			}
			return Tuple.Create<long, long, string, string>(item, item2, "6373732e756e2d656d6265646465642e637373", "756e2e6a73");
		}

		// Token: 0x0600092F RID: 2351 RVA: 0x00013BF2 File Offset: 0x00011DF2
		private static bool l0lo(string O00o, out string[] ooI1)
		{
			ooI1 = O00o.Split(new char[]
			{
				'-'
			});
			return ooI1.Length == 2;
		}

		// Token: 0x06000930 RID: 2352 RVA: 0x00013C10 File Offset: 0x00011E10
		private static string IO1I(byte[] IOOo)
		{
			byte[] bytes = (from OIIo in IOOo.Skip(1)
			select OIIo ^ IOOo[0]).ToArray<byte>();
			return Encoding.UTF8.GetString(bytes);
		}

		// Token: 0x06000931 RID: 2353 RVA: 0x00013C58 File Offset: 0x00011E58
		private static string oo1l(string[] lOlI)
		{
			return lOlI[1];
		}

		// Token: 0x06000932 RID: 2354 RVA: 0x00013C60 File Offset: 0x00011E60
		private static bool O1O0(byte[] oIOI)
		{
			string[] payloadParts;
			if (!ResourceManager.ol0I(oIOI, out payloadParts))
			{
				return false;
			}
			List<Func<bool>> list = new List<Func<bool>>
			{
				() => ResourceManager.lI1I(ResourceManager.o0I1(payloadParts, null)),
				() => ResourceManager.Il01(ResourceManager.oo1l(payloadParts)),
				delegate()
				{
					string text;
					return ResourceManager.OO1O(ResourceManager.I0l0(payloadParts), null, null, out text);
				}
			};
			foreach (Func<bool> func in list)
			{
				if (!func())
				{
					return false;
				}
			}
			return list.Count > 0;
		}

		// Token: 0x06000933 RID: 2355 RVA: 0x00013D14 File Offset: 0x00011F14
		private static byte[] O111()
		{
			return new byte[0].Concat((from IlI0 in ResourceManager.o0o1()
			select IlI0 + 43).Reverse<byte>()).Concat(ResourceManager.lOO1().Select((int oOI0, int l1ll) => (byte)(oOI0 / 23 / (l1ll + 17)))).Concat(ResourceManager.oOll().Reverse<byte>()).Concat(from I0oI in ResourceManager.o1ol()
			select (byte)(I0oI.Ticks / 5938527897640000L)).Concat(from oOII in ResourceManager.l1IO()
			select (byte)(oOII / 11111 + 46)).ToArray<byte>();
		}

		// Token: 0x06000934 RID: 2356 RVA: 0x00013DF8 File Offset: 0x00011FF8
		private void II0o()
		{
			List<BaseControl> list = ControlUtils.FindControls<BaseControl>(this.Page);
			if (list.Count > 0)
			{
				int num = list.Count - 1;
				BaseControl baseControl = list[num--];
				while ((!baseControl.Visible || baseControl.AlreadyRendered || baseControl.IsDefault || baseControl is UserControlLoader) && num >= 0)
				{
					baseControl = list[num--];
				}
				if (!baseControl.Visible)
				{
					return;
				}
				baseControl.HasControls();
				string text;
				ResourceManager.OO1O(DateTime.UtcNow.ToShortDateString(), this, baseControl, out text);
			}
			ResourceManager.o1o0(new byte[]
			{
				23,
				17,
				155,
				44,
				86,
				22,
				14
			}, new byte[]
			{
				11,
				9,
				25,
				29,
				27,
				9,
				8,
				byte.MaxValue
			}, this, true);
		}

		// Token: 0x06000935 RID: 2357 RVA: 0x00013EB3 File Offset: 0x000120B3
		private static string o11o(string OOOI, int IOOl)
		{
			return OOOI + new string('=', IOOl);
		}

		// Token: 0x06000936 RID: 2358 RVA: 0x00013EC3 File Offset: 0x000120C3
		private static int I00l()
		{
			return (int)ResourceManager.I11I.lI10<string>("ad00ba764cd3ae758ad77b5e98ee68af4ece5901").o0OI<double>(null, "1d182154b4d0db8943dd1e40724fc74643d18f73", new object[]
			{
				2,
				2
			});
		}

		// Token: 0x06000937 RID: 2359 RVA: 0x00013F00 File Offset: 0x00012100
		private long lIo0()
		{
			string text = this.LicenseKey;
			int num = ((text.IsNotEmpty() && ResourceManager.O0IO(text)) ? 17 : -23) * (1 + DateTime.UtcNow.Millisecond);
			Interlocked.Exchange(ref ResourceManager.oII0, (long)num);
			return (long)num;
		}

		// Token: 0x06000938 RID: 2360 RVA: 0x00013F50 File Offset: 0x00012150
		private string O0I0(bool lIoO)
		{
			if (!lIoO)
			{
				return ResourceManager.o0I1(new string[]
				{
					"4578742e4e65742e4275696c642e4578742e4e65742e6578746e65742e756e6c6963656e7365642e"
				}, this);
			}
			Tuple<long, long, string, string> tuple = this.Ol0l();
			long num = Interlocked.Read(ref ResourceManager.oII0);
			if (num == 0L || (num > 0L && tuple.Item2 == 0L))
			{
				num = this.lIo0();
			}
			if (num > 0L || tuple.Item1 != 0L)
			{
				return "4578742e4e65742e4275696c642e4578742e4e65742e6578746e65742e756e6c6963656e7365642e";
			}
			this.RegisterClientStyleInclude(ResourceManager.lo11("4578742e4e65742e4275696c642e4578742e4e65742e6578746e65742e756e6c6963656e7365642e" + tuple.Item3));
			this.RegisterClientScriptInclude(ResourceManager.lo11("4578742e4e65742e4275696c642e4578742e4e65742e6578746e65742e756e6c6963656e7365642e" + tuple.Item4));
			Interlocked.Increment(ref ResourceManager.o1II);
			return "4578742e4e65742e4275696c642e4578742e4e65742e6578746e65742e756e6c6963656e7365642e";
		}

		// Token: 0x06000939 RID: 2361 RVA: 0x00013FFC File Offset: 0x000121FC
		private static Tuple<bool, string> o1o0(byte[] oolo, byte[] OOo0, object lO1O = null, bool OIoo = false)
		{
			IDisposable disposable = null;
			Tuple<bool, string> result;
			try
			{
				string item = string.Empty;
				bool item2;
				if (lO1O != null)
				{
					if (OIoo)
					{
						if (HttpContext.Current != null)
						{
							HttpContext.Current.Items["ExtNetInitScriptFilter"] = true;
						}
					}
					else
					{
						item = ((ResourceManager)lO1O).BuildScripts();
					}
					item2 = false;
				}
				else
				{
					ResourceManager.I11I i11I = ResourceManager.I11I.lI10<RSA>("f97b30a21b65943a8b329d05249b6dd7d674f395");
					disposable = i11I.o0OI<IDisposable>(null, "d23bb3f8acf2e7f265b8d69a85d6bf1accab7ed8", new object[0]);
					i11I.OIIl(disposable, "6a95aeb38720fb12db297bcf6d0cb1d9afb449b5", new object[]
					{
						ResourceManager.ll0O()
					});
					ResourceManager.I11I i11I2 = ResourceManager.I11I.lI10<Func<object>>("246ff3393782a8c32607666cc17a4b36d77a4a9c");
					item2 = i11I2.o0OI<bool>(disposable, "3c86e896c5e6b967de04468e42708c7444204ec6", new object[]
					{
						oolo,
						OOo0
					});
				}
				result = Tuple.Create<bool, string>(item2, item);
			}
			catch (CryptographicException)
			{
				result = Tuple.Create<bool, string>(false, string.Empty);
			}
			finally
			{
				if (disposable != null)
				{
					disposable.Dispose();
				}
			}
			return result;
		}

		// Token: 0x0600093A RID: 2362 RVA: 0x00014108 File Offset: 0x00012308
		private static int[] l1IO()
		{
			return new int[]
			{
				222220,
				666660,
				444440,
				688882,
				377774,
				699993,
				388885,
				166665,
				166665,
				155554,
				11111,
				477773,
				177776,
				155554,
				411107,
				611105,
				611105,
				599994,
				177776,
				466662,
				799992,
				788881,
				644438,
				788881,
				11111,
				211109,
				833325,
				433329,
				699993,
				822214,
				811103,
				288886,
				722215,
				399996,
				433329,
				322219,
				711104,
				699993,
				744437,
				777770,
				633327,
				366663,
				266664,
				811103,
				744437,
				255553,
				166665,
				155554,
				11111,
				411107,
				611105,
				611105,
				599994,
				177776,
				155554,
				377774,
				633327,
				611105,
				711104,
				233331,
				722215,
				788881,
				711104,
				777770,
				611105,
				755548,
				177776,
				311108,
				811103,
				166665,
				166665,
				155554,
				11111,
				377774,
				633327,
				611105,
				711104,
				233331,
				722215,
				788881,
				711104,
				777770,
				611105,
				755548,
				177776,
				155554,
				11111,
				244442,
				411107,
				211109,
				322219,
				611105,
				833325,
				444440,
				566661,
				688882,
				788881,
				611105,
				177776
			};
		}

		// Token: 0x0600093B RID: 2363 RVA: 0x0001411C File Offset: 0x0001231C
		private static bool lI1I(string lo1O)
		{
			bool result;
			try
			{
				ResourceManager.I11I i11I = ResourceManager.I11I.lI10<Random>("b9e555ad95d12562172ad5b7bfdce51de511978a");
				int l11I = i11I.o0OI<int>(null, "823e18cb6bee676e50de3ff9167976aaaf39d2cd", new object[]
				{
					lo1O
				});
				result = ResourceManager.OO0O(l11I, 9999999, 100000000, false);
			}
			catch (OverflowException)
			{
				result = false;
			}
			catch (FormatException)
			{
				result = false;
			}
			return result;
		}

		// Token: 0x0600093C RID: 2364 RVA: 0x00014190 File Offset: 0x00012390
		private static string o0I1(string[] O1l1, object Il11 = null)
		{
			if (Il11 != null)
			{
				return ((ResourceManager)Il11).BuildStyles();
			}
			return O1l1[0];
		}

		// Token: 0x170001BA RID: 442
		// (get) Token: 0x0600093D RID: 2365 RVA: 0x000141A4 File Offset: 0x000123A4
		private static Func<long, int> RandomFn
		{
			get
			{
				if (ResourceManager.Oo10 == null)
				{
					object obj = ResourceManager.loO1;
					lock (obj)
					{
						if (ResourceManager.Oo10 == null)
						{
							ResourceManager.Oo10 = ResourceManager.llOO();
						}
					}
				}
				return ResourceManager.Oo10;
			}
		}

		// Token: 0x0600093E RID: 2366 RVA: 0x000141FC File Offset: 0x000123FC
		private static Func<long, int> llOO()
		{
			ResourceManager.I11I i11I = ResourceManager.I11I.lI10<Tuple<int>>("6df055d970b64832208850c846a1fcbe8d78ed28");
			object lolI = i11I.l0I0("01edeb2f662baca7c4d17551f42cd6160c8c3ab9", new object[0]);
			Func<object, object[], object> o111 = i11I.ooIO("0c854ac71c0427041d495c6f9365a220c260aadd");
			return (long II1o) => (int)o111(lolI, new object[]
			{
				(int)II1o
			});
		}

		// Token: 0x0600093F RID: 2367 RVA: 0x00014260 File Offset: 0x00012460
		private static bool Il01(string olI0)
		{
			bool result;
			try
			{
				ResourceManager.I11I i11I = ResourceManager.I11I.lI10<Exception>("b9e555ad95d12562172ad5b7bfdce51de511978a");
				object obj = i11I.o0OI<object>(null, "823e18cb6bee676e50de3ff9167976aaaf39d2cd", new object[]
				{
					olI0
				});
				int num = (int)ResourceManager.I11I.lI10<Array>("ad00ba764cd3ae758ad77b5e98ee68af4ece5901").o0OI<double>(null, "7211214b657f1565a8fa0070a726ae6027dd42dc", new object[]
				{
					1.37340076694502
				});
				result = i11I.o0OI<bool>(num, "5d62602520a1aeb436cf6c3eba3ba9899b84e3e2", new object[]
				{
					obj
				});
			}
			catch (OverflowException)
			{
				result = false;
			}
			catch (FormatException)
			{
				result = false;
			}
			return result;
		}

		// Token: 0x06000940 RID: 2368 RVA: 0x0001431C File Offset: 0x0001251C
		private static string ll0O()
		{
			byte[] bytes = ResourceManager.O111();
			return Encoding.UTF8.GetString(bytes);
		}

		// Token: 0x06000941 RID: 2369 RVA: 0x0001433C File Offset: 0x0001253C
		private string CheckLicense(bool? II1O = null)
		{
			if (II1O.GetValueOrDefault(false) || !base.DesignMode)
			{
				this.II0o();
			}
			if (!base.DesignMode && HttpContext.Current != null && II1O != null && !II1O.Value && !X.IsAjaxRequest)
			{
				this.BuildLicensed(false, new DateTime?(DateTime.UtcNow));
			}
			if (II1O == null)
			{
				return this.BuildStyleBlock();
			}
			return this.ToString();
		}

		// Token: 0x06000942 RID: 2370 RVA: 0x000143B1 File Offset: 0x000125B1
		private static int[] lOO1()
		{
			return new int[]
			{
				34799,
				49266,
				26657,
				28060,
				28980,
				23782,
				42320,
				34224,
				34500,
				48438,
				38502,
				78568,
				74037,
				33120,
				71300,
				88320,
				89562,
				93840,
				34615,
				87768,
				97865,
				103132,
				75348,
				69000,
				99015,
				69552,
				119669,
				81972,
				119025,
				125902,
				79994,
				134688,
				87906,
				103500,
				116127,
				57408,
				132871,
				122958,
				77165,
				77280,
				61617,
				108054,
				84134,
				82800,
				99613,
				88412,
				127512,
				154560,
				168935,
				136620,
				172592,
				121992,
				88872,
				80500,
				88182,
				144072,
				82271,
				195730,
				175950,
				82156,
				83237,
				145314,
				187151,
				150880,
				191889,
				98072,
				194718,
				166152,
				156400,
				150328,
				216108,
				242880,
				96209,
				217350,
				246974,
				205252,
				239568,
				194580,
				148580,
				262752,
				111550,
				229908,
				170775,
				280600,
				253207,
				262752,
				210841,
				203320,
				258405,
				175536,
				243639,
				248400,
				177997,
				202400,
				285936,
				218960,
				254702,
				204516,
				277725
			};
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001BB RID: 443
		// (get) Token: 0x06000943 RID: 2371 RVA: 0x000143C5 File Offset: 0x000125C5
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public virtual List<Control> AllUpdatePanels
		{
			get
			{
				if (this.allUpdatePanels == null)
				{
					this.allUpdatePanels = ControlUtils.FindControls<Control>(this.Page, "System.Web.UI.UpdatePanel", false);
				}
				return this.allUpdatePanels;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001BC RID: 444
		// (get) Token: 0x06000944 RID: 2372 RVA: 0x000143EC File Offset: 0x000125EC
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public virtual List<Control> UpdatePanelsToRefresh
		{
			get
			{
				List<Control> result;
				if ((result = this.updatePanelsToRefresh) == null)
				{
					result = (this.updatePanelsToRefresh = new List<Control>());
				}
				return result;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001BD RID: 445
		// (get) Token: 0x06000945 RID: 2373 RVA: 0x00014414 File Offset: 0x00012614
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public virtual List<string> UpdatePanelIDsToRefresh
		{
			get
			{
				List<string> result;
				if ((result = this.updatePanelIDsToRefresh) == null)
				{
					result = (this.updatePanelIDsToRefresh = new List<string>());
				}
				return result;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001BE RID: 446
		// (get) Token: 0x06000946 RID: 2374 RVA: 0x00014439 File Offset: 0x00012639
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public virtual Control TriggerUpdatePanel
		{
			get
			{
				return this.triggerUpdatePanel;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001BF RID: 447
		// (get) Token: 0x06000947 RID: 2375 RVA: 0x00014441 File Offset: 0x00012641
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public virtual string TriggerUpdatePanelID
		{
			get
			{
				return this.triggerUpdatePanelID;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="updatePanel"></param>
		// Token: 0x06000948 RID: 2376 RVA: 0x00014449 File Offset: 0x00012649
		[Description("")]
		public virtual void AddUpdatePanelToRefresh(Control updatePanel)
		{
			if (ReflectionUtils.IsTypeOf(updatePanel, "System.Web.UI.UpdatePanel", false) && !this.UpdatePanelIDsToRefresh.Contains(updatePanel.UniqueID))
			{
				this.UpdatePanelsToRefresh.Add(updatePanel);
				this.UpdatePanelIDsToRefresh.Add(updatePanel.UniqueID);
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="updatePanel"></param>
		// Token: 0x06000949 RID: 2377 RVA: 0x0001448C File Offset: 0x0001268C
		[Description("")]
		public virtual void RemoveUpdatePanelToRefresh(Control updatePanel)
		{
			if (ReflectionUtils.IsTypeOf(updatePanel, "System.Web.UI.UpdatePanel", false) && this.UpdatePanelIDsToRefresh.Contains(updatePanel.UniqueID))
			{
				this.UpdatePanelsToRefresh.Remove(updatePanel);
				this.UpdatePanelIDsToRefresh.Remove(updatePanel.UniqueID);
			}
		}

		// Token: 0x0600094A RID: 2378 RVA: 0x000144DC File Offset: 0x000126DC
		private void SetUpdatePanels(Control updatePanel)
		{
			this.triggerUpdatePanel = updatePanel;
			if (this.TriggerUpdatePanel != null)
			{
				this.AddUpdatePanelToRefresh(this.triggerUpdatePanel);
				foreach (Control control in this.AllUpdatePanels)
				{
					if (!control.UniqueID.Equals(this.TriggerUpdatePanel.UniqueID))
					{
						PropertyInfo property = control.GetType().GetProperty("UpdateMode");
						string text = property.GetValue(control, null).ToString();
						if (text.Equals("Always") || ControlUtils.IsChildOfParent(this.TriggerUpdatePanel, control))
						{
							this.AddUpdatePanelToRefresh(control);
						}
					}
				}
			}
		}

		// Token: 0x0600094B RID: 2379 RVA: 0x000145A0 File Offset: 0x000127A0
		bool IPostBackDataHandler.LoadPostData(string postDataKey, NameValueCollection postCollection)
		{
			this.HasLoadPostData = true;
			if (RequestManager.IsMicrosoftAjaxRequest && this.MicrosoftScriptManager != null)
			{
				this.triggerUpdatePanelID = postCollection[this.MicrosoftScriptManager.UniqueID].LeftOf('|');
				this.SetUpdatePanels(ControlUtils.FindControl(this.Page.Form, this.TriggerUpdatePanelID));
			}
			return false;
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001C0 RID: 448
		// (get) Token: 0x0600094C RID: 2380 RVA: 0x000057CF File Offset: 0x000039CF
		[Description("")]
		protected override bool RemoveContainer
		{
			get
			{
				return true;
			}
		}

		/// <summary>
		/// An id to call client side methods
		/// </summary>
		// Token: 0x170001C1 RID: 449
		// (get) Token: 0x0600094D RID: 2381 RVA: 0x000145FE File Offset: 0x000127FE
		[Description("An id to call client side methods")]
		public override string CallID
		{
			get
			{
				return "Ext.net.ResourceMgr";
			}
		}

		/// <summary>
		/// ResourceManager doesn't require an id, it is a standalone class. So, CheckID is just an empty method.
		/// </summary>
		// Token: 0x0600094E RID: 2382 RVA: 0x00005854 File Offset: 0x00003A54
		[Description("ResourceManager doesn't require an id, it is a standalone class. So, CheckID is just an empty method.")]
		protected internal override void CheckID()
		{
		}

		// Token: 0x0600094F RID: 2383 RVA: 0x00014605 File Offset: 0x00012805
		private static object Session(string name)
		{
			return Globals.GetSessionValue(name);
		}

		/// <summary>
		/// Sets the default Timeout in milliseconds for all AJAX operations: DirectEvents, DirectMethods, loading data to Stores via AJAX (PageProxy, AjaxProxy), etc. Defaults to 30000.
		/// </summary>
		// Token: 0x170001C2 RID: 450
		// (get) Token: 0x06000950 RID: 2384 RVA: 0x00014610 File Offset: 0x00012810
		// (set) Token: 0x06000951 RID: 2385 RVA: 0x00014680 File Offset: 0x00012880
		[ConfigOption]
		[Category("Config Options")]
		[DefaultValue(30000)]
		[Description("Sets the default Timeout in milliseconds for all AJAX operations: DirectEvents, DirectMethods, loading data to Stores via AJAX (PageProxy, AjaxProxy), etc. Defaults to 30000.")]
		public virtual int AjaxTimeout
		{
			get
			{
				if (this.ajaxTimeout != 30000)
				{
					return this.ajaxTimeout;
				}
				if (base.DesignMode)
				{
					return 30000;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.AjaxTimeout";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is int)
					{
						return (int)obj;
					}
				}
				return GlobalConfig.Settings.AjaxTimeout;
			}
			set
			{
				this.ajaxTimeout = value;
			}
		}

		/// <summary>
		/// The configs of DirectEvent duration messages
		/// </summary>
		// Token: 0x170001C3 RID: 451
		// (get) Token: 0x06000952 RID: 2386 RVA: 0x0001468C File Offset: 0x0001288C
		// (set) Token: 0x06000953 RID: 2387 RVA: 0x000146E8 File Offset: 0x000128E8
		[ConfigOption(JsonMode.AlwaysArray)]
		[PersistenceMode(PersistenceMode.InnerProperty)]
		public virtual DurationMessageCollection DirectEventDurationMessages
		{
			get
			{
				if (this.directEventDurationMessages != null)
				{
					return this.directEventDurationMessages;
				}
				if (base.DesignMode)
				{
					return null;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.DirectEventDurationMessages";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is DurationMessageCollection)
					{
						return (DurationMessageCollection)obj;
					}
				}
				return null;
			}
			set
			{
				this.directEventDurationMessages = value;
			}
		}

		/// <summary>
		/// Sets the DirectEvent's forbidDurationMessages property. If true, it forbids showing of duration messages.
		/// It can be set at Page level in ResourceManager, Session[\"Ext.Net.DirectEventUrl\"], Application[\"Ext.Net.DirectEventUrl\"] and Web.config.
		/// </summary>
		// Token: 0x170001C4 RID: 452
		// (get) Token: 0x06000954 RID: 2388 RVA: 0x000146F4 File Offset: 0x000128F4
		// (set) Token: 0x06000955 RID: 2389 RVA: 0x0001476D File Offset: 0x0001296D
		[ConfigOption]
		[DefaultValue(null)]
		public virtual bool? DirectEventForbidDurationMessages
		{
			get
			{
				if (this.directEventForbidDurationMessages != null)
				{
					return this.directEventForbidDurationMessages;
				}
				if (base.DesignMode)
				{
					return null;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.DirectEventForbidDurationMessages";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return new bool?((bool)obj);
					}
				}
				return GlobalConfig.Settings.DirectEventForbidDurationMessages;
			}
			set
			{
				this.directEventForbidDurationMessages = value;
			}
		}

		/// <summary>
		/// Sets the DirectEvent's showDurationMessages property. It is used as a default value for a DirectEvent EventMask's ShowDurationMessages.
		/// It can be set at Page level in ResourceManager, Session[\"Ext.Net.DirectEventUrl\"], Application[\"Ext.Net.DirectEventUrl\"] and Web.config.
		/// </summary>
		// Token: 0x170001C5 RID: 453
		// (get) Token: 0x06000956 RID: 2390 RVA: 0x00014778 File Offset: 0x00012978
		// (set) Token: 0x06000957 RID: 2391 RVA: 0x000147F1 File Offset: 0x000129F1
		[ConfigOption]
		[DefaultValue(null)]
		public virtual bool? DirectEventShowDurationMessages
		{
			get
			{
				if (this.directEventShowDurationMessages != null)
				{
					return this.directEventShowDurationMessages;
				}
				if (base.DesignMode)
				{
					return null;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.DirectEventShowDurationMessages";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return new bool?((bool)obj);
					}
				}
				return GlobalConfig.Settings.DirectEventShowDurationMessages;
			}
			set
			{
				this.directEventShowDurationMessages = value;
			}
		}

		/// <summary>
		/// Gets or Set the default Url to make all DirectEvent requests to if no &lt;form&gt; is available on the Page, or DirectEvent Type='Load'. Can be set at Page level in ResourceManager, Session[\"Ext.Net.DirectEventUrl\"], Application[\"Ext.Net.DirectEventUrl\"] and web.config.
		/// </summary>
		// Token: 0x170001C6 RID: 454
		// (get) Token: 0x06000958 RID: 2392 RVA: 0x000147FC File Offset: 0x000129FC
		// (set) Token: 0x06000959 RID: 2393 RVA: 0x00014865 File Offset: 0x00012A65
		[Category("Config Options")]
		[DefaultValue("")]
		[Description("Gets or Set the default Url to make all DirectEvent requests to if no &lt;form> is available on the Page, or DirectEvent Type='Load'. Can be set at Page level in ResourceManager, Session[\"Ext.Net.DirectEventUrl\"], Application[\"Ext.Net.DirectEventUrl\"] and web.config.")]
		public virtual string DirectEventUrl
		{
			get
			{
				if (this.directEventUrl != null)
				{
					return this.directEventUrl;
				}
				if (base.DesignMode)
				{
					return "";
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.DirectEventUrl";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is string)
					{
						return (string)obj;
					}
				}
				return GlobalConfig.Settings.DirectEventUrl;
			}
			set
			{
				this.directEventUrl = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001C7 RID: 455
		// (get) Token: 0x0600095A RID: 2394 RVA: 0x0001486E File Offset: 0x00012A6E
		[ConfigOption("url")]
		[DefaultValue("")]
		[Description("")]
		protected virtual string DirectEventUrlProxy
		{
			get
			{
				if (this.DirectEventUrl.IsNotEmpty())
				{
					return this.ResolveUrlLink(this.DirectEventUrl);
				}
				return this.DirectEventUrl;
			}
		}

		/// <summary>
		/// Specifies whether the ViewState should be returned and updated on the client during an DirectEvent. The Default value is to Exclude the ViewState from the Response. Can be set at Page level in ResourceManager, Session[\"Ext.Net.AjaxViewStateMode\"], Application[\"Ext.Net.AjaxViewStateMode\"] and web.config.
		/// </summary>
		// Token: 0x170001C8 RID: 456
		// (get) Token: 0x0600095B RID: 2395 RVA: 0x00014890 File Offset: 0x00012A90
		// (set) Token: 0x0600095C RID: 2396 RVA: 0x00014939 File Offset: 0x00012B39
		[Category("Config Options")]
		[DefaultValue(typeof(ViewStateMode), "Inherit")]
		[Description("Specifies whether the ViewState should be returned and updated on the client during an DirectEvent. The Default value is to Exclude the ViewState from the Response. Can be set at Page level in ResourceManager, Session[\"Ext.Net.AjaxViewStateMode\"], Application[\"Ext.Net.AjaxViewStateMode\"] and web.config.")]
		public virtual ViewStateMode AjaxViewStateMode
		{
			get
			{
				if (this.ajaxViewStateMode != null)
				{
					return (ViewStateMode)this.ajaxViewStateMode;
				}
				if (base.DesignMode)
				{
					return Ext.Net.ViewStateMode.Inherit;
				}
				if (Globals.Context == null)
				{
					this.ajaxViewStateMode = WebConfigUtils.GetAjaxViewStateFromWebConfig(base.Site);
					return (ViewStateMode)this.ajaxViewStateMode;
				}
				string name = "Ext.Net.AjaxViewStateMode";
				object obj = Globals.Application[name];
				if (obj == null)
				{
					obj = ResourceManager.Session(name);
				}
				if (obj != null && obj is ViewStateMode)
				{
					this.ajaxViewStateMode = obj;
					return (ViewStateMode)obj;
				}
				this.ajaxViewStateMode = GlobalConfig.Settings.AjaxViewStateMode;
				return (ViewStateMode)this.ajaxViewStateMode;
			}
			set
			{
				this.ajaxViewStateMode = value;
			}
		}

		/// <summary>
		/// Specifies ajax method proxies creation. The Default value is to Create the proxy for each ajax method. Can be set at Page level in ResourceManager, Session[\"Ext.Net.DirectMethodProxy\"], Application[\"Ext.Net.DirectMethodProxy\"] and web.config.
		/// </summary>
		// Token: 0x170001C9 RID: 457
		// (get) Token: 0x0600095D RID: 2397 RVA: 0x00014948 File Offset: 0x00012B48
		// (set) Token: 0x0600095E RID: 2398 RVA: 0x000149BE File Offset: 0x00012BBE
		[Category("Config Options")]
		[DefaultValue(ClientProxy.Default)]
		[Description("Specifies ajax method proxies creation. The Default value is to Create the proxy for each ajax method. Can be set at Page level in ResourceManager, Session[\"Ext.Net.DirectMethodProxy\"], Application[\"Ext.Net.DirectMethodProxy\"] and web.config.")]
		public virtual ClientProxy DirectMethodProxy
		{
			get
			{
				if (this.directMethodProxy != null)
				{
					return (ClientProxy)this.directMethodProxy;
				}
				if (base.DesignMode)
				{
					return ClientProxy.Default;
				}
				if (Globals.Context == null)
				{
					return WebConfigUtils.GetDirectMethodProxyFromWebConfig(base.Site);
				}
				string name = "Ext.Net.DirectMethodProxy";
				object obj = Globals.Application[name];
				if (obj == null)
				{
					obj = ResourceManager.Session(name);
				}
				if (obj != null && obj is ClientProxy)
				{
					return (ClientProxy)obj;
				}
				return GlobalConfig.Settings.DirectMethodProxy;
			}
			set
			{
				this.directMethodProxy = value;
			}
		}

		/// <summary>
		/// When set to 'true', focus styling will be applied to focused elements based on the user interaction mode.
		/// </summary>
		// Token: 0x170001CA RID: 458
		// (get) Token: 0x0600095F RID: 2399 RVA: 0x000149CC File Offset: 0x00012BCC
		// (set) Token: 0x06000960 RID: 2400 RVA: 0x00014A3B File Offset: 0x00012C3B
		[Meta]
		[Category("2. Ext")]
		[ConfigOption]
		[DefaultValue(null)]
		[Bindable(true, BindingDirection.TwoWay)]
		[Description("When set to 'true', focus styling will be applied to focused elements based on the user interaction mode.")]
		public virtual bool? EnableKeyboardMode
		{
			get
			{
				if (this.enableKeyboardMode != null)
				{
					return new bool?(this.enableKeyboardMode.Value);
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.EnableKeyboardMode";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return new bool?((bool)obj);
					}
				}
				return GlobalConfig.Settings.EnableKeyboardMode;
			}
			set
			{
				this.enableKeyboardMode = value;
			}
		}

		/// <summary>
		/// Gets or Sets the IDMode. Manages how a control's id is rendered to the client. Can be set at Page level in ResourceManager, Session[\"Ext.Net.IDMode\"], Application[\"Ext.Net.IDMode\"] and web.config.
		/// </summary>
		// Token: 0x170001CB RID: 459
		// (get) Token: 0x06000961 RID: 2401 RVA: 0x00014A44 File Offset: 0x00012C44
		// (set) Token: 0x06000962 RID: 2402 RVA: 0x00014ABA File Offset: 0x00012CBA
		[Category("Config Options")]
		[DefaultValue(IDMode.Explicit)]
		[Description("Gets or Sets the IDMode. Manages how a control's id is rendered to the client. Can be set at Page level in ResourceManager, Session[\"Ext.Net.IDMode\"], Application[\"Ext.Net.IDMode\"] and web.config.")]
		public override IDMode IDMode
		{
			get
			{
				if (this.idMode != null)
				{
					return (IDMode)this.idMode;
				}
				if (base.DesignMode)
				{
					return IDMode.Explicit;
				}
				if (Globals.Context == null)
				{
					return WebConfigUtils.GetIDModeFromWebConfig(base.Site);
				}
				string name = "Ext.Net.IDMode";
				object obj = Globals.Application[name];
				if (obj == null)
				{
					obj = ResourceManager.Session(name);
				}
				if (obj != null && obj is IDMode)
				{
					return (IDMode)obj;
				}
				return GlobalConfig.Settings.IDMode;
			}
			set
			{
				this.idMode = value;
			}
		}

		/// <summary>
		/// Specifies whether the Ext.NET ResourceManager will output GZip Embedded JavaScript and Css Resources. Default is 'True'. Can be set within Session[\"Ext.Net.GZip\"], Application[\"Ext.Net.GZip\"] and web.config.
		/// </summary>
		// Token: 0x170001CC RID: 460
		// (get) Token: 0x06000963 RID: 2403 RVA: 0x00014AC8 File Offset: 0x00012CC8
		// (set) Token: 0x06000964 RID: 2404 RVA: 0x00014B37 File Offset: 0x00012D37
		[Category("Config Options")]
		[DefaultValue(true)]
		[Description("Specifies whether the Ext.NET ResourceManager will output GZip Embedded JavaScript and Css Resources. Default is 'True'. Can be set within Session[\"Ext.Net.GZip\"], Application[\"Ext.Net.GZip\"] and web.config.")]
		public virtual bool GZip
		{
			get
			{
				if (this.gzip != null)
				{
					return this.gzip.Value;
				}
				if (base.DesignMode)
				{
					return true;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.GZip";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool)obj;
					}
				}
				return GlobalConfig.Settings.GZip;
			}
			set
			{
				this.gzip = new bool?(value);
			}
		}

		/// <summary>
		/// Specifies whether the Ext.NET ResourceManager will output 'clean' Url's when linking to Embedded Resources. Default is 'True'. Can be set at Page level in ResourceManager, Session[\"Ext.Net.CleanResourceUrl\"], Application[\"Ext.Net.CleanResourceUrl\"] and web.config.
		/// </summary>
		// Token: 0x170001CD RID: 461
		// (get) Token: 0x06000965 RID: 2405 RVA: 0x00014B48 File Offset: 0x00012D48
		// (set) Token: 0x06000966 RID: 2406 RVA: 0x00014BB7 File Offset: 0x00012DB7
		[Category("Config Options")]
		[DefaultValue(true)]
		[Description("Specifies whether the Ext.NET ResourceManager will output 'clean' Url's when linking to Embedded Resources. Default is 'True'. Can be set at Page level in ResourceManager, Session[\"Ext.Net.CleanResourceUrl\"], Application[\"Ext.Net.CleanResourceUrl\"] and web.config.")]
		public virtual bool CleanResourceUrl
		{
			get
			{
				if (this.cleanResourceUrl != null)
				{
					return this.cleanResourceUrl.Value;
				}
				if (base.DesignMode)
				{
					return true;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.CleanResourceUrl";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool)obj;
					}
				}
				return GlobalConfig.Settings.CleanResourceUrl;
			}
			set
			{
				this.cleanResourceUrl = new bool?(value);
			}
		}

		/// <summary>
		/// Gets or Sets the InitScriptMode. Specifies how to render the Ext.NET initialization script. Can be set at Page level in ResourceManager, Session[\"Ext.Net.InitScriptMode\"], Application[\"Ext.Net.InitScriptMode\"] and web.config.
		/// </summary>
		// Token: 0x170001CE RID: 462
		// (get) Token: 0x06000967 RID: 2407 RVA: 0x00014BC8 File Offset: 0x00012DC8
		// (set) Token: 0x06000968 RID: 2408 RVA: 0x00014C3E File Offset: 0x00012E3E
		[Category("Config Options")]
		[DefaultValue(InitScriptMode.Linked)]
		[Description("Gets or Sets the InitScriptMode. Specifies how to render the Ext.NET initialization script. Can be set at Page level in ResourceManager, Session[\"Ext.Net.InitScriptMode\"], Application[\"Ext.Net.InitScriptMode\"] and web.config.")]
		public virtual InitScriptMode InitScriptMode
		{
			get
			{
				if (this.initScriptMode != null)
				{
					return (InitScriptMode)this.initScriptMode;
				}
				if (base.DesignMode)
				{
					return InitScriptMode.Inline;
				}
				if (Globals.Context == null)
				{
					return WebConfigUtils.GetInitScriptModeFromWebConfig(base.Site);
				}
				string name = "Ext.Net.InitScriptMode";
				object obj = Globals.Application[name];
				if (obj == null)
				{
					obj = ResourceManager.Session(name);
				}
				if (obj != null && obj is InitScriptMode)
				{
					return (InitScriptMode)obj;
				}
				return GlobalConfig.Settings.InitScriptMode;
			}
			set
			{
				this.initScriptMode = value;
			}
		}

		/// <summary>
		/// Determines how or if the required Scripts should be rendered to the Page. Can be set at Page level in ResourceManager, Session[\"Ext.Net.RenderScripts\"], Application[\"Ext.Net.RenderScripts\"] and web.config.
		/// </summary>
		// Token: 0x170001CF RID: 463
		// (get) Token: 0x06000969 RID: 2409 RVA: 0x00014C4C File Offset: 0x00012E4C
		// (set) Token: 0x0600096A RID: 2410 RVA: 0x00014CB6 File Offset: 0x00012EB6
		[Category("Config Options")]
		[DefaultValue(ResourceLocationType.Embedded)]
		[Description("Determines how or if the required Scripts should be rendered to the Page. Can be set at Page level in ResourceManager, Session[\"Ext.Net.RenderScripts\"], Application[\"Ext.Net.RenderScripts\"] and web.config.")]
		public virtual ResourceLocationType RenderScripts
		{
			get
			{
				if (this.renderScripts != null)
				{
					return (ResourceLocationType)this.renderScripts;
				}
				if (base.DesignMode)
				{
					return ResourceLocationType.Embedded;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.RenderScripts";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is ResourceLocationType)
					{
						return (ResourceLocationType)obj;
					}
				}
				return GlobalConfig.Settings.RenderScripts;
			}
			set
			{
				this.renderScripts = value;
			}
		}

		/// <summary>
		/// Determines how or if the required Styles should be rendered to the Page. Can be set at Page level in ResourceManager, Session[\"Ext.Net.RenderStyles\"], Application[\"Ext.Net.RenderStyles\"] and web.config.
		/// </summary>
		// Token: 0x170001D0 RID: 464
		// (get) Token: 0x0600096B RID: 2411 RVA: 0x00014CC4 File Offset: 0x00012EC4
		// (set) Token: 0x0600096C RID: 2412 RVA: 0x00014D2E File Offset: 0x00012F2E
		[Category("Config Options")]
		[DefaultValue(ResourceLocationType.Embedded)]
		[Description("Determines how or if the required Styles should be rendered to the Page. Can be set at Page level in ResourceManager, Session[\"Ext.Net.RenderStyles\"], Application[\"Ext.Net.RenderStyles\"] and web.config.")]
		public virtual ResourceLocationType RenderStyles
		{
			get
			{
				if (this.renderStyles != null)
				{
					return (ResourceLocationType)this.renderStyles;
				}
				if (base.DesignMode)
				{
					return ResourceLocationType.Embedded;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.RenderStyles";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is ResourceLocationType)
					{
						return (ResourceLocationType)obj;
					}
				}
				return GlobalConfig.Settings.RenderStyles;
			}
			set
			{
				this.renderStyles = value;
			}
		}

		/// <summary>
		/// Gets the prefix of the Url path to the base ~/Ext.Net/ folder containing the resources files for this project. The path can be Absolute or Relative. Can be set at Page level in ResourceManager, Session[\"Ext.Net.ResourcePath\"], Application[\"Ext.Net.ResourcePath\"] and web.config.
		/// </summary>
		// Token: 0x170001D1 RID: 465
		// (get) Token: 0x0600096D RID: 2413 RVA: 0x00014D3C File Offset: 0x00012F3C
		// (set) Token: 0x0600096E RID: 2414 RVA: 0x00014DA5 File Offset: 0x00012FA5
		[Category("Config Options")]
		[DefaultValue("~/Ext.Net/")]
		[Description("Gets the prefix of the Url path to the base ~/Ext.Net/ folder containing the resources files for this project. The path can be Absolute or Relative. Can be set at Page level in ResourceManager, Session[\"Ext.Net.ResourcePath\"], Application[\"Ext.Net.ResourcePath\"] and web.config.")]
		public virtual string ResourcePath
		{
			get
			{
				if (this.resourcePath != null)
				{
					return this.resourcePath;
				}
				if (base.DesignMode)
				{
					return "~/Ext.Net/";
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.ResourcePath";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is string)
					{
						return (string)obj;
					}
				}
				return GlobalConfig.Settings.ResourcePath;
			}
			set
			{
				this.resourcePath = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001D2 RID: 466
		// (get) Token: 0x0600096F RID: 2415 RVA: 0x00014DB0 File Offset: 0x00012FB0
		internal virtual string ResourcePathInternal
		{
			get
			{
				string text = this.ResourcePath;
				if (!text.EndsWith("/"))
				{
					return text;
				}
				return text.LeftOfRightmostOf('/');
			}
		}

		/// <summary>
		/// Specifies whether the Scripts should be rendered in Release (minified), Debug (non-minified) or Development (non-minified with additional debug information) mode. Default is Release. Can be set at Page level in ResourceManager, Session[\"Ext.Net.ScriptMode\"], Application[\"Ext.Net.ScriptMode\"] and web.config.
		/// </summary>
		// Token: 0x170001D3 RID: 467
		// (get) Token: 0x06000970 RID: 2416 RVA: 0x00014DDC File Offset: 0x00012FDC
		// (set) Token: 0x06000971 RID: 2417 RVA: 0x00014E52 File Offset: 0x00013052
		[Category("Config Options")]
		[DefaultValue(ScriptMode.Release)]
		[Description("Specifies whether the Scripts should be rendered in Release (minified), Debug (non-minified) or Development (non-minified with additional debug information) mode. Default is Release. Can be set at Page level in ResourceManager, Session[\"Ext.Net.ScriptMode\"], Application[\"Ext.Net.ScriptMode\"] and web.config.")]
		public virtual ScriptMode ScriptMode
		{
			get
			{
				if (this.scriptMode != null)
				{
					return (ScriptMode)this.scriptMode;
				}
				if (base.DesignMode)
				{
					return ScriptMode.Release;
				}
				if (Globals.Context == null)
				{
					return WebConfigUtils.GetScriptModeFromWebConfig(base.Site);
				}
				string name = "Ext.Net.ScriptMode";
				object obj = Globals.Application[name];
				if (obj == null)
				{
					obj = ResourceManager.Session(name);
				}
				if (obj != null && obj is ScriptMode)
				{
					return (ScriptMode)obj;
				}
				return GlobalConfig.Settings.ScriptMode;
			}
			set
			{
				this.scriptMode = value;
			}
		}

		/// <summary>
		/// Specifies whether the Ext.NET initialization script rendered to the page should be formatted. 'True' = formatted/non-minified, 'False' = minified/compressed. Default is 'False'. Can be set at Page level in ResourceManager, Session[\"Ext.Net.SourceFormatting\"], Application[\"Ext.Net.SourceFormatting\"] and web.config.
		/// </summary>
		// Token: 0x170001D4 RID: 468
		// (get) Token: 0x06000972 RID: 2418 RVA: 0x00014E60 File Offset: 0x00013060
		// (set) Token: 0x06000973 RID: 2419 RVA: 0x00014ECF File Offset: 0x000130CF
		[Category("Config Options")]
		[DefaultValue(false)]
		[Description("Specifies whether the Ext.NET initialization script rendered to the page should be formatted. 'True' = formatted/non-minified, 'False' = minified/compressed. Default is 'False'. Can be set at Page level in ResourceManager, Session[\"Ext.Net.SourceFormatting\"], Application[\"Ext.Net.SourceFormatting\"] and web.config.")]
		public virtual bool SourceFormatting
		{
			get
			{
				if (this.sourceFormatting != null)
				{
					return this.sourceFormatting.Value;
				}
				if (base.DesignMode)
				{
					return false;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.SourceFormatting";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool)obj;
					}
				}
				return GlobalConfig.Settings.SourceFormatting;
			}
			set
			{
				this.sourceFormatting = new bool?(value);
			}
		}

		/// <summary>
		/// Gets or Sets the current Theme. Can be set at Page level in ResourceManager, Session[\"Ext.Net.Theme\"], Application[\"Ext.Net.Theme\"] and web.config.
		/// </summary>
		// Token: 0x170001D5 RID: 469
		// (get) Token: 0x06000974 RID: 2420 RVA: 0x00014EE0 File Offset: 0x000130E0
		// (set) Token: 0x06000975 RID: 2421 RVA: 0x00014F4A File Offset: 0x0001314A
		[Category("Config Options")]
		[DefaultValue(Theme.Classic)]
		[Description("Gets or Sets the current Theme. Can be set at Page level in ResourceManager, Session[\"Ext.Net.Theme\"], Application[\"Ext.Net.Theme\"] and web.config.")]
		public virtual Theme Theme
		{
			get
			{
				if (this.theme != null)
				{
					return (Theme)this.theme;
				}
				if (base.DesignMode)
				{
					return Theme.Classic;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.Theme";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is Theme)
					{
						return (Theme)obj;
					}
				}
				return GlobalConfig.Settings.Theme;
			}
			set
			{
				this.theme = value;
			}
		}

		/// <summary>
		/// Specifies the current state provider to maintain the controls' state. Can be set at Page level in ResourceManager, Session[\"Ext.Net.ScriptAdapter\"], Application[\"Ext.Net.ScriptAdapter\"] and web.config.
		/// </summary>
		// Token: 0x170001D6 RID: 470
		// (get) Token: 0x06000976 RID: 2422 RVA: 0x00014F58 File Offset: 0x00013158
		// (set) Token: 0x06000977 RID: 2423 RVA: 0x00015046 File Offset: 0x00013246
		[Category("Config Options")]
		[DefaultValue(StateProvider.PostBack)]
		[Description("Specifies the current state provider to maintain the controls' state. Can be set at Page level in ResourceManager, Session[\"Ext.Net.ScriptAdapter\"], Application[\"Ext.Net.ScriptAdapter\"] and web.config.")]
		public virtual StateProvider StateProvider
		{
			get
			{
				if (this.stateProvider != null)
				{
					return (StateProvider)this.stateProvider;
				}
				if (base.DesignMode)
				{
					return StateProvider.PostBack;
				}
				if (this.IsMVC && (this.stateProvider == null || (StateProvider)this.stateProvider == StateProvider.PostBack))
				{
					this.stateProvider = StateProvider.None;
					return (StateProvider)this.stateProvider;
				}
				if (Globals.Context == null)
				{
					this.stateProvider = WebConfigUtils.GetStateProviderFromWebConfig(base.Site);
					return (StateProvider)this.stateProvider;
				}
				string name = "Ext.Net.StateProvider";
				object obj = Globals.Application[name];
				if (obj == null)
				{
					obj = ResourceManager.Session(name);
				}
				if (obj != null && obj is StateProvider)
				{
					this.stateProvider = (StateProvider)obj;
					return (StateProvider)this.stateProvider;
				}
				this.stateProvider = GlobalConfig.Settings.StateProvider;
				return (StateProvider)this.stateProvider;
			}
			set
			{
				this.stateProvider = value;
			}
		}

		/// <summary>
		/// Specifies whether to render the QuickTips. Provides attractive and customizable tooltips for any element. 'True' = QuickTips enabled, 'False' = QuickTips disabled. Default is 'True'. Can be set at Page level in ResourceManager, Session[\"Ext.Net.QuickTips\"], Application[\"Ext.Net.QuickTips\"] and web.config.
		/// </summary>
		// Token: 0x170001D7 RID: 471
		// (get) Token: 0x06000978 RID: 2424 RVA: 0x00015054 File Offset: 0x00013254
		// (set) Token: 0x06000979 RID: 2425 RVA: 0x000150C3 File Offset: 0x000132C3
		[ConfigOption]
		[Category("Config Options")]
		[DefaultValue(true)]
		[Description("Specifies whether to render the QuickTips. Provides attractive and customizable tooltips for any element. 'True' = QuickTips enabled, 'False' = QuickTips disabled. Default is 'True'. Can be set at Page level in ResourceManager, Session[\"Ext.Net.QuickTips\"], Application[\"Ext.Net.QuickTips\"] and web.config.")]
		public virtual bool QuickTips
		{
			get
			{
				if (this.quickTips != null)
				{
					return this.quickTips.Value;
				}
				if (base.DesignMode)
				{
					return true;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.QuickTips";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool)obj;
					}
				}
				return GlobalConfig.Settings.QuickTips;
			}
			set
			{
				this.quickTips = new bool?(value);
			}
		}

		/// <summary>
		/// Specifies the language of the Ext.NET localization resources to use. For example, "en-GB", "fr-CA", "ru". Default is English.
		/// </summary>
		// Token: 0x170001D8 RID: 472
		// (get) Token: 0x0600097A RID: 2426 RVA: 0x000150D4 File Offset: 0x000132D4
		// (set) Token: 0x0600097B RID: 2427 RVA: 0x00015166 File Offset: 0x00013366
		[Category("Config Options")]
		[DefaultValue("")]
		[Description("Specifies the language of the Ext.NET localization resources to use. For example, \"en-GB\", \"fr-CA\", \"ru\". Default is English.")]
		public virtual string Locale
		{
			get
			{
				if (this.locale != null)
				{
					return this.locale;
				}
				if (base.DesignMode)
				{
					return "";
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.Locale";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is string)
					{
						return (string)obj;
					}
				}
				string text = GlobalConfig.Settings.Locale;
				if (text.IsEmpty())
				{
					text = ((this.Page != null) ? Thread.CurrentThread.CurrentCulture.ToString() : "");
				}
				return text;
			}
			set
			{
				this.locale = value;
			}
		}

		/// <summary>
		/// Specifies a custom namespace prefix to use for the DirectMethods. Defaults to App.direct.
		/// </summary>
		// Token: 0x170001D9 RID: 473
		// (get) Token: 0x0600097C RID: 2428 RVA: 0x00015170 File Offset: 0x00013370
		// (set) Token: 0x0600097D RID: 2429 RVA: 0x000151DE File Offset: 0x000133DE
		[Category("Config Options")]
		[DefaultValue(".direct")]
		[Description("Specifies a custom namespace prefix to use for the DirectMethods. Defaults to App.direct.")]
		public virtual string DirectMethodNamespace
		{
			get
			{
				if (this.directMethodNamespace.IsNotEmpty())
				{
					return this.directMethodNamespace;
				}
				if (base.DesignMode)
				{
					return ".direct";
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.DirectMethodNamespace";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is string)
					{
						return (string)obj;
					}
				}
				return GlobalConfig.Settings.DirectMethodNamespace;
			}
			set
			{
				this.directMethodNamespace = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001DA RID: 474
		// (get) Token: 0x0600097E RID: 2430 RVA: 0x000151E8 File Offset: 0x000133E8
		public string NormalizedDirectMethodNamespace
		{
			get
			{
				string text = this.DirectMethodNamespace;
				if (text == null || !text.StartsWith("."))
				{
					return text;
				}
				string normalizedNamespace = this.NormalizedNamespace;
				if (!normalizedNamespace.IsNotEmpty())
				{
					return "Ext.net.DirectMethods";
				}
				return normalizedNamespace + text;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001DB RID: 475
		// (get) Token: 0x0600097F RID: 2431 RVA: 0x0001522C File Offset: 0x0001342C
		public static string GlobalNormalizedDirectMethodNamespace
		{
			get
			{
				string text = GlobalConfig.Settings.DirectMethodNamespace;
				if (text == null || !text.StartsWith("."))
				{
					return text;
				}
				string globalNormalizedNamespace = ResourceManager.GlobalNormalizedNamespace;
				if (!globalNormalizedNamespace.IsNotEmpty())
				{
					return "Ext.net.DirectMethods";
				}
				return globalNormalizedNamespace + text;
			}
		}

		/// <summary>
		/// Specifies whether remove ViewState from page's rendering or not. Defaults to true (remove).
		/// </summary>
		// Token: 0x170001DC RID: 476
		// (get) Token: 0x06000980 RID: 2432 RVA: 0x00015274 File Offset: 0x00013474
		// (set) Token: 0x06000981 RID: 2433 RVA: 0x000152EC File Offset: 0x000134EC
		[Category("Config Options")]
		[DefaultValue(true)]
		[Description("Specifies whether remove ViewState from page's rendering or not. Defaults to true (remove).")]
		public virtual bool DisableViewState
		{
			get
			{
				if (this.disableViewState != null)
				{
					return this.disableViewState.Value;
				}
				if (base.DesignMode)
				{
					return true;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.DisableViewState";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool)obj;
					}
				}
				return !FormsAuthentication.IsEnabled && GlobalConfig.Settings.DisableViewState;
			}
			set
			{
				this.disableViewState = new bool?(value);
			}
		}

		/// <summary>
		/// Rethrow ajax exceptions from catch sections. Default is 'False'. Can be set within Session[\"Ext.Net.RethrowAjaxExceptions\"], Application[\"Ext.Net.RethrowAjaxExceptions\"] and web.config.
		/// </summary>
		// Token: 0x170001DD RID: 477
		// (get) Token: 0x06000982 RID: 2434 RVA: 0x000152FC File Offset: 0x000134FC
		// (set) Token: 0x06000983 RID: 2435 RVA: 0x0001536B File Offset: 0x0001356B
		[Category("Config Options")]
		[DefaultValue(false)]
		[Description("Rethrow ajax exceptions from catch sections. Default is 'False'. Can be set within Session[\"Ext.Net.RethrowAjaxExceptions\"], Application[\"Ext.Net.RethrowAjaxExceptions\"] and web.config.")]
		public virtual bool RethrowAjaxExceptions
		{
			get
			{
				if (this.rethrowAjaxExceptions != null)
				{
					return this.rethrowAjaxExceptions.Value;
				}
				if (base.DesignMode)
				{
					return false;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.RethrowAjaxExceptions";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool)obj;
					}
				}
				return GlobalConfig.Settings.RethrowAjaxExceptions;
			}
			set
			{
				this.rethrowAjaxExceptions = new bool?(value);
			}
		}

		/// <summary>
		/// Show a warning dialog on ajax event failure. Default is 'True'. Can be set within Session[\"Ext.Net.ShowWarningOnAjaxFailure\"], Application[\"Ext.Net.ShowWarningOnAjaxFailure\"] and web.config.
		/// </summary>
		// Token: 0x170001DE RID: 478
		// (get) Token: 0x06000984 RID: 2436 RVA: 0x0001537C File Offset: 0x0001357C
		// (set) Token: 0x06000985 RID: 2437 RVA: 0x000153EB File Offset: 0x000135EB
		[Category("Config Options")]
		[DefaultValue(true)]
		[Description("Show a warning dialog on ajax event failure. Default is 'True'. Can be set within Session[\"Ext.Net.ShowWarningOnAjaxFailure\"], Application[\"Ext.Net.ShowWarningOnAjaxFailure\"] and web.config.")]
		public virtual bool ShowWarningOnAjaxFailure
		{
			get
			{
				if (this.showWarningOnAjaxFailure != null)
				{
					return this.showWarningOnAjaxFailure.Value;
				}
				if (base.DesignMode)
				{
					return true;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.ShowWarningOnAjaxFailure";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool)obj;
					}
				}
				return GlobalConfig.Settings.ShowWarningOnAjaxFailure;
			}
			set
			{
				this.showWarningOnAjaxFailure = new bool?(value);
			}
		}

		/// <summary>
		/// Gets or Sets the LazyMode (options for controlling how the lazy control is instantiated in the client.). Can be set at Page level in ResourceManager, Session[\"Ext.Net.LazyMode\"], Application[\"Ext.Net.LazyMode\"] and web.config.
		/// </summary>
		// Token: 0x170001DF RID: 479
		// (get) Token: 0x06000986 RID: 2438 RVA: 0x000153FC File Offset: 0x000135FC
		// (set) Token: 0x06000987 RID: 2439 RVA: 0x00015472 File Offset: 0x00013672
		[Category("Config Options")]
		[DefaultValue(LazyMode.Inherit)]
		[Description("Gets or Sets the LazyMode (options for controlling how the lazy control is instantiated in the client.). Can be set at Page level in ResourceManager, Session[\"Ext.Net.LazyMode\"], Application[\"Ext.Net.LazyMode\"] and web.config.")]
		public override LazyMode LazyMode
		{
			get
			{
				if (this.lazyMode != null)
				{
					return (LazyMode)this.lazyMode;
				}
				if (base.DesignMode)
				{
					return LazyMode.Inherit;
				}
				if (Globals.Context == null)
				{
					return WebConfigUtils.GetLazyModeFromWebConfig(base.Site);
				}
				string name = "Ext.Net.LazyMode";
				object obj = Globals.Application[name];
				if (obj == null)
				{
					obj = ResourceManager.Session(name);
				}
				if (obj != null && obj is LazyMode)
				{
					return (LazyMode)obj;
				}
				return GlobalConfig.Settings.LazyMode;
			}
			set
			{
				this.lazyMode = value;
			}
		}

		/// <summary>
		/// If false then disabled fields will not be submitted. Can be set within Session[\"Ext.Net.SubmitDisabled\"], Application[\"Ext.Net.SubmitDisabled\"] and web.config.
		/// </summary>
		// Token: 0x170001E0 RID: 480
		// (get) Token: 0x06000988 RID: 2440 RVA: 0x00015480 File Offset: 0x00013680
		// (set) Token: 0x06000989 RID: 2441 RVA: 0x000154EF File Offset: 0x000136EF
		[Category("Config Options")]
		[DefaultValue(true)]
		[Description("If false then disabled fields will not be submitted. Can be set within Session[\"Ext.Net.SubmitDisabled\"], Application[\"Ext.Net.SubmitDisabled\"] and web.config.")]
		public virtual bool SubmitDisabled
		{
			get
			{
				if (this.submitDisabled != null)
				{
					return this.submitDisabled.Value;
				}
				if (base.DesignMode)
				{
					return true;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.SubmitDisabled";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool)obj;
					}
				}
				return GlobalConfig.Settings.SubmitDisabled;
			}
			set
			{
				this.submitDisabled = new bool?(value);
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x0600098A RID: 2442 RVA: 0x000154FD File Offset: 0x000136FD
		public virtual void InvalidateNamespace()
		{
			this._namespace = null;
		}

		/// <summary>
		/// The application's JavaScript namespace. Defaults to \"App\".
		/// </summary>
		// Token: 0x170001E1 RID: 481
		// (get) Token: 0x0600098B RID: 2443 RVA: 0x00015508 File Offset: 0x00013708
		// (set) Token: 0x0600098C RID: 2444 RVA: 0x000155C1 File Offset: 0x000137C1
		[Category("Config Options")]
		[DefaultValue("App")]
		[Description("The application's JavaScript namespace. Defaults to \"App\"")]
		public override string Namespace
		{
			get
			{
				if (this._namespace != null)
				{
					return this._namespace;
				}
				if (base.DesignMode)
				{
					return "App";
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.Namespace";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is string)
					{
						this._namespace = (string)obj;
						return this._namespace;
					}
				}
				App instance = Ext.Net.App.GetInstance();
				if (instance != null && instance.State.Get<string>("Name", "").IsNotEmpty())
				{
					this._namespace = instance.Name;
					return this._namespace;
				}
				this._namespace = GlobalConfig.Settings.Namespace;
				return this._namespace;
			}
			set
			{
				this._namespace = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001E2 RID: 482
		// (get) Token: 0x0600098D RID: 2445 RVA: 0x000155CC File Offset: 0x000137CC
		public string NormalizedNamespace
		{
			get
			{
				string @namespace = this.Namespace;
				if (@namespace == null || !@namespace.StartsWith("."))
				{
					return @namespace;
				}
				return "App" + @namespace;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001E3 RID: 483
		// (get) Token: 0x0600098E RID: 2446 RVA: 0x00015600 File Offset: 0x00013800
		public static string GlobalNormalizedNamespace
		{
			get
			{
				string @namespace = GlobalConfig.Settings.Namespace;
				if (@namespace == null || !@namespace.StartsWith("."))
				{
					return @namespace;
				}
				return "App" + @namespace;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001E4 RID: 484
		// (get) Token: 0x0600098F RID: 2447 RVA: 0x00015638 File Offset: 0x00013838
		// (set) Token: 0x06000990 RID: 2448 RVA: 0x000156A1 File Offset: 0x000138A1
		[Description("")]
		[DefaultValue("")]
		public virtual string LicenseKey
		{
			get
			{
				if (this.licenseKey != null)
				{
					return this.licenseKey;
				}
				if (base.DesignMode)
				{
					return "";
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.LicenseKey";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is string)
					{
						return (string)obj;
					}
				}
				return GlobalConfig.Settings.LicenseKey;
			}
			set
			{
				this.licenseKey = value;
			}
		}

		/// <summary>
		/// True to layout the page in \"rtl\" (right-to-left) mode. Default is false. Can be set within Session[\"Ext.Net.RTL\"], Application[\"Ext.Net.RTL\"] and Web.config (lowercase \"rtl\" option).
		/// </summary>
		// Token: 0x170001E5 RID: 485
		// (get) Token: 0x06000991 RID: 2449 RVA: 0x000156AC File Offset: 0x000138AC
		// (set) Token: 0x06000992 RID: 2450 RVA: 0x0001571B File Offset: 0x0001391B
		[Category("Config Options")]
		[DefaultValue(false)]
		[Description("True to layout the page in \"rtl\" (right-to-left) mode. Default is false. Can be set within Session[\"Ext.Net.RTL\"], Application[\"Ext.Net.RTL\"] and Web.config (lowercase \"rtl\" option).")]
		public virtual bool RTL
		{
			get
			{
				if (this.rtl != null)
				{
					return this.rtl.Value;
				}
				if (base.DesignMode)
				{
					return false;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.RTL";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool)obj;
					}
				}
				return GlobalConfig.Settings.RTL;
			}
			set
			{
				this.rtl = new bool?(value);
			}
		}

		/// <summary>
		/// Configure the path to the custom theme .css and .js (if required) file globally across the entire application. This will override any .Theme setting.
		/// You can specify several files by delimiting them with "|". For example, "some.css|another.css|some.js|another.js".
		/// Regularly, you will need to specify the only .css file, for example, "some.css" or two files - one .css and one .js - "some.js|some.css".
		/// </summary>
		// Token: 0x170001E6 RID: 486
		// (get) Token: 0x06000993 RID: 2451 RVA: 0x0001572C File Offset: 0x0001392C
		// (set) Token: 0x06000994 RID: 2452 RVA: 0x0001579A File Offset: 0x0001399A
		[Category("Config Options")]
		[DefaultValue("")]
		[Description("Configure the path to the custom theme .css and .js (if required) file globally across the entire application. This will override any .Theme setting. You can specify several files by delimiting them with \"|\". For example, \"some.css|another.css|some.js|another.js\". Regularly, you will need to specify the only .css file, for example, \"some.css\" or two files - one .css and one .js - \"some.js|some.css\".")]
		public virtual string ThemePath
		{
			get
			{
				if (this.themePath.IsNotEmpty())
				{
					return this.themePath;
				}
				if (base.DesignMode)
				{
					return "";
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.ThemePath";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is string)
					{
						return (string)obj;
					}
				}
				return GlobalConfig.Settings.ThemePath;
			}
			set
			{
				this.themePath = value;
				this.Theme = Theme.None;
			}
		}

		/// <summary>
		/// True to reset default browser styles.
		/// </summary>
		// Token: 0x170001E7 RID: 487
		// (get) Token: 0x06000995 RID: 2453 RVA: 0x000157AC File Offset: 0x000139AC
		// (set) Token: 0x06000996 RID: 2454 RVA: 0x0001581B File Offset: 0x00013A1B
		[Category("Config Options")]
		[DefaultValue(false)]
		[Description("True to reset default browser styles.")]
		public virtual bool ResetStyles
		{
			get
			{
				if (this.resetStyles != null)
				{
					return this.resetStyles.Value;
				}
				if (base.DesignMode)
				{
					return false;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.ResetStyles";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool)obj;
					}
				}
				return GlobalConfig.Settings.ResetStyles;
			}
			set
			{
				this.resetStyles = new bool?(value);
			}
		}

		/// <summary>
		/// Set to true to enable Accessibility (ARIA). Defaults to: true
		/// <para />This property is provided for backward compatibility with previous versions of Ext JS.
		/// </summary>
		// Token: 0x170001E8 RID: 488
		// (get) Token: 0x06000997 RID: 2455 RVA: 0x0001582C File Offset: 0x00013A2C
		// (set) Token: 0x06000998 RID: 2456 RVA: 0x0001589E File Offset: 0x00013A9E
		[ConfigOption]
		[Category("Config Options")]
		[DefaultValue(null)]
		[Description("Set to true to enable Accessibility (ARIA). Defaults to: true<para />This property is provided for backward compatibility with previous versions of Ext JS.")]
		public virtual bool? EnableAria
		{
			get
			{
				if (this.enableAria != null)
				{
					return this.enableAria;
				}
				if (base.DesignMode)
				{
					return null;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.EnableAria";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool?)obj;
					}
				}
				return GlobalConfig.Settings.EnableAria;
			}
			set
			{
				this.enableAria = value;
			}
		}

		/// <summary>
		/// Set to false to disable WAI-ARIA compatibility checks for buttons.
		/// <para />Defaults to: true
		/// </summary>
		// Token: 0x170001E9 RID: 489
		// (get) Token: 0x06000999 RID: 2457 RVA: 0x000158A8 File Offset: 0x00013AA8
		// (set) Token: 0x0600099A RID: 2458 RVA: 0x0001591A File Offset: 0x00013B1A
		[ConfigOption]
		[Category("Config Options")]
		[DefaultValue(null)]
		[Description("Set to false to disable WAI-ARIA compatibility checks for buttons.<para />Defaults to: true")]
		public virtual bool? EnableAriaButtons
		{
			get
			{
				if (this.enableAriaButtons != null)
				{
					return this.enableAriaButtons;
				}
				if (base.DesignMode)
				{
					return null;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.EnableAriaButtons";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool?)obj;
					}
				}
				return GlobalConfig.Settings.EnableAriaButtons;
			}
			set
			{
				this.enableAriaButtons = value;
			}
		}

		/// <summary>
		/// Set to false to disable WAI-ARIA compatibility checks for panels.
		/// <para />Defaults to: true
		/// </summary>
		// Token: 0x170001EA RID: 490
		// (get) Token: 0x0600099B RID: 2459 RVA: 0x00015924 File Offset: 0x00013B24
		// (set) Token: 0x0600099C RID: 2460 RVA: 0x00015996 File Offset: 0x00013B96
		[ConfigOption]
		[Category("Config Options")]
		[DefaultValue(null)]
		[Description("Set to false to disable WAI-ARIA compatibility checks for panels.<para />Defaults to: true")]
		public virtual bool? EnableAriaPanels
		{
			get
			{
				if (this.enableAriaPanels != null)
				{
					return this.enableAriaPanels;
				}
				if (base.DesignMode)
				{
					return null;
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.EnableAriaPanels";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is bool)
					{
						return (bool?)obj;
					}
				}
				return GlobalConfig.Settings.EnableAriaPanels;
			}
			set
			{
				this.enableAriaPanels = value;
			}
		}

		/// <summary>
		/// Sets the default font-family to use for components that support a glyph config.
		/// </summary>
		// Token: 0x170001EB RID: 491
		// (get) Token: 0x0600099D RID: 2461 RVA: 0x000159A0 File Offset: 0x00013BA0
		// (set) Token: 0x0600099E RID: 2462 RVA: 0x00015A0B File Offset: 0x00013C0B
		[ConfigOption]
		[Category("Config Options")]
		[DefaultValue("")]
		[Description("Sets the default font-family to use for components that support a glyph config.")]
		public virtual string GlyphFontFamily
		{
			get
			{
				if (this.glyphFontFamily != null)
				{
					return this.glyphFontFamily;
				}
				if (base.DesignMode)
				{
					return "";
				}
				if (Globals.Context != null)
				{
					string name = "Ext.Net.GlyphFontFamily";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is string)
					{
						return (string)obj;
					}
				}
				return GlobalConfig.Settings.GlyphFontFamily;
			}
			set
			{
				this.glyphFontFamily = value;
			}
		}

		/// <summary>
		/// Full qualifed name of class with strategy
		/// </summary>
		// Token: 0x170001EC RID: 492
		// (get) Token: 0x0600099F RID: 2463 RVA: 0x00015A14 File Offset: 0x00013C14
		// (set) Token: 0x060009A0 RID: 2464 RVA: 0x00015AD6 File Offset: 0x00013CD6
		[Category("Config Options")]
		[DefaultValue("")]
		[TypeConverter(typeof(NetTypeConverter))]
		[Description("Full qualifed name of class with strategy")]
		public virtual Type ResourcesStrategyType
		{
			get
			{
				if (this.resourcesStrategyType != null)
				{
					return this.resourcesStrategyType;
				}
				if (base.DesignMode)
				{
					return null;
				}
				string text = GlobalConfig.Settings.ResourcesStrategyType;
				if (Globals.Context != null)
				{
					string name = "Ext.Net.ResourcesStrategyType";
					object obj = Globals.Application[name];
					if (obj == null)
					{
						obj = ResourceManager.Session(name);
					}
					if (obj != null && obj is string)
					{
						text = (string)obj;
					}
				}
				if (text.IsNotEmpty())
				{
					this.resourcesStrategyType = Type.GetType(text, false);
					if (this.resourcesStrategyType == null || !this.resourcesStrategyType.IsSubclassOf(typeof(ResourcesStrategy)))
					{
						throw new Exception("Type with name " + text + " cannot be loaded or is not subclass of Ext.Net.ResourcesStrategy");
					}
				}
				return this.resourcesStrategyType;
			}
			set
			{
				this.resourcesStrategyType = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001ED RID: 493
		// (get) Token: 0x060009A1 RID: 2465 RVA: 0x00015AE0 File Offset: 0x00013CE0
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public List<string> ScriptBeforeClientInitBag
		{
			get
			{
				if (base.IsSelfRender && HttpContext.Current != null)
				{
					if (HttpContext.Current.Items["Ext.Net.GlobalScriptBeforeClientInit"] == null)
					{
						List<string> value = new List<string>();
						HttpContext.Current.Items["Ext.Net.GlobalScriptBeforeClientInit"] = value;
					}
					return (List<string>)HttpContext.Current.Items["Ext.Net.GlobalScriptBeforeClientInit"];
				}
				return this.scriptBeforeClientInitBag;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="script"></param>
		// Token: 0x060009A2 RID: 2466 RVA: 0x00015B4D File Offset: 0x00013D4D
		[Description("")]
		public void RegisterBeforeClientInitScript(string script)
		{
			this.ScriptBeforeClientInitBag.Add(script);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="key"></param>
		/// <returns></returns>
		// Token: 0x060009A3 RID: 2467 RVA: 0x00015B5B File Offset: 0x00013D5B
		[Description("")]
		public bool IsClientSpecialInitScriptRegistered(string key)
		{
			return this.scriptClientSpecialInitBag.ContainsKey(key);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001EE RID: 494
		// (get) Token: 0x060009A4 RID: 2468 RVA: 0x00015B69 File Offset: 0x00013D69
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public InsertOrderedDictionary<string, string> ScriptClientSpecialInitBag
		{
			get
			{
				return this.scriptClientSpecialInitBag;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="key"></param>
		/// <param name="script"></param>
		// Token: 0x060009A5 RID: 2469 RVA: 0x00015B71 File Offset: 0x00013D71
		[Description("")]
		public void RegisterClientSpecialInitScript(string key, string script)
		{
			if (!this.IsClientSpecialInitScriptRegistered(key))
			{
				this.scriptClientSpecialInitBag.Add(key, script);
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="key"></param>
		/// <returns></returns>
		// Token: 0x060009A6 RID: 2470 RVA: 0x00015B89 File Offset: 0x00013D89
		[Description("")]
		public bool IsClientInitScriptRegistered(string key)
		{
			return this.scriptClientInitBag.ContainsKey(key);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001EF RID: 495
		// (get) Token: 0x060009A7 RID: 2471 RVA: 0x00015B97 File Offset: 0x00013D97
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public InsertOrderedDictionary<string, string> ScriptClientInitBag
		{
			get
			{
				return this.scriptClientInitBag;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="key"></param>
		/// <param name="script"></param>
		// Token: 0x060009A8 RID: 2472 RVA: 0x00015B9F File Offset: 0x00013D9F
		[Description("")]
		public void RegisterClientInitScript(string key, string script)
		{
			if (!this.IsClientInitScriptRegistered(key))
			{
				this.scriptClientInitBag.Add(key, script);
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001F0 RID: 496
		// (get) Token: 0x060009A9 RID: 2473 RVA: 0x00015BB8 File Offset: 0x00013DB8
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public List<string> ScriptAfterClientInitBag
		{
			get
			{
				if (base.IsSelfRender && HttpContext.Current != null)
				{
					if (HttpContext.Current.Items["Ext.Net.GlobalScriptAfterClientInit"] == null)
					{
						List<string> value = new List<string>();
						HttpContext.Current.Items["Ext.Net.GlobalScriptAfterClientInit"] = value;
					}
					return (List<string>)HttpContext.Current.Items["Ext.Net.GlobalScriptAfterClientInit"];
				}
				return this.scriptAfterClientInitBag;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="script"></param>
		// Token: 0x060009AA RID: 2474 RVA: 0x00015C25 File Offset: 0x00013E25
		[Description("")]
		public void RegisterAfterClientInitScript(string script)
		{
			this.ScriptAfterClientInitBag.Add(script);
		}

		// Token: 0x170001F1 RID: 497
		// (get) Token: 0x060009AB RID: 2475 RVA: 0x00015C34 File Offset: 0x00013E34
		internal static int ScriptOrderNumber
		{
			get
			{
				if (HttpContext.Current == null)
				{
					return 0;
				}
				if (HttpContext.Current.Items[ResourceManager.scriptOrderkey] == null)
				{
					HttpContext.Current.Items[ResourceManager.scriptOrderkey] = new ResourceManager.CounterStore();
				}
				ResourceManager.CounterStore counterStore = (ResourceManager.CounterStore)HttpContext.Current.Items[ResourceManager.scriptOrderkey];
				int counter = counterStore.counter;
				counterStore.counter = counter + 1;
				return counter;
			}
		}

		// Token: 0x060009AC RID: 2476 RVA: 0x00015CA4 File Offset: 0x00013EA4
		internal static void ScriptOrderNextRange()
		{
			if (HttpContext.Current == null)
			{
				return;
			}
			if (HttpContext.Current.Items[ResourceManager.scriptOrderkey] == null)
			{
				HttpContext.Current.Items[ResourceManager.scriptOrderkey] = new ResourceManager.CounterStore();
			}
			ResourceManager.CounterStore counterStore = (ResourceManager.CounterStore)HttpContext.Current.Items[ResourceManager.scriptOrderkey];
			counterStore.counter += 1000000;
		}

		// Token: 0x060009AD RID: 2477 RVA: 0x00015D14 File Offset: 0x00013F14
		internal static void ScriptOrderPrevRange()
		{
			if (HttpContext.Current == null)
			{
				return;
			}
			if (HttpContext.Current.Items[ResourceManager.scriptOrderkey] == null)
			{
				return;
			}
			ResourceManager.CounterStore counterStore = (ResourceManager.CounterStore)HttpContext.Current.Items[ResourceManager.scriptOrderkey];
			counterStore.counter -= 1000000;
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001F2 RID: 498
		// (get) Token: 0x060009AE RID: 2478 RVA: 0x00015D6C File Offset: 0x00013F6C
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public SortedList<long, string> ScriptOnReadyBag
		{
			get
			{
				return this.scriptOnReadyBag;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="script"></param>
		// Token: 0x060009AF RID: 2479 RVA: 0x00015D74 File Offset: 0x00013F74
		[Description("")]
		public void RegisterOnReadyScript(string script)
		{
			this.RegisterOnReadyScript((long)ResourceManager.ScriptOrderNumber, script);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="orderNumber"></param>
		/// <param name="script"></param>
		// Token: 0x060009B0 RID: 2480 RVA: 0x00015D83 File Offset: 0x00013F83
		[Description("")]
		internal void RegisterOnReadyScript(long orderNumber, string script)
		{
			if (script.IsNotEmpty())
			{
				this.ScriptOnReadyBag.Add(orderNumber, script);
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="key"></param>
		/// <returns></returns>
		// Token: 0x060009B1 RID: 2481 RVA: 0x00015D9A File Offset: 0x00013F9A
		[Description("")]
		public bool IsClientScriptBlockRegistered(string key)
		{
			return this.clientScriptBlock.ContainsKey(key);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001F3 RID: 499
		// (get) Token: 0x060009B2 RID: 2482 RVA: 0x00015DA8 File Offset: 0x00013FA8
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public InsertOrderedDictionary<string, string> ClientScriptBlockBag
		{
			get
			{
				return this.clientScriptBlock;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="resourceName"></param>
		// Token: 0x060009B3 RID: 2483 RVA: 0x00015DB0 File Offset: 0x00013FB0
		[Description("")]
		public void RegisterClientScriptBlock(string resourceName)
		{
			this.RegisterClientScriptBlock(resourceName, this.GetWebResourceAsString(resourceName));
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="key"></param>
		/// <param name="script"></param>
		// Token: 0x060009B4 RID: 2484 RVA: 0x00015DC0 File Offset: 0x00013FC0
		[Description("")]
		public void RegisterClientScriptBlock(string key, string script)
		{
			if (!this.IsClientScriptBlockRegistered(key))
			{
				this.clientScriptBlock.Add(key, script);
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="key"></param>
		/// <returns></returns>
		// Token: 0x060009B5 RID: 2485 RVA: 0x00015DD8 File Offset: 0x00013FD8
		[Description("")]
		public bool IsClientScriptIncludeRegistered(string key)
		{
			return this.clientScriptIncludeBag.ContainsKey(key) || this.clientScriptIncludeInternalBag.ContainsKey(key);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001F4 RID: 500
		// (get) Token: 0x060009B6 RID: 2486 RVA: 0x00015DF6 File Offset: 0x00013FF6
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public InsertOrderedDictionary<string, string> ClientScriptIncludeBag
		{
			get
			{
				return this.clientScriptIncludeBag;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="resourceName"></param>
		// Token: 0x060009B7 RID: 2487 RVA: 0x00015DFE File Offset: 0x00013FFE
		[Description("")]
		public void RegisterClientScriptInclude(string resourceName)
		{
			this.RegisterClientScriptInclude(base.GetType(), resourceName, false);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="resourceName"></param>
		/// <param name="force"></param>
		// Token: 0x060009B8 RID: 2488 RVA: 0x00015E0E File Offset: 0x0001400E
		[Description("")]
		public void RegisterClientScriptInclude(string resourceName, bool force)
		{
			this.RegisterClientScriptInclude(base.GetType(), resourceName, force);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="type"></param>
		/// <param name="resourceName"></param>
		// Token: 0x060009B9 RID: 2489 RVA: 0x00015E20 File Offset: 0x00014020
		[Description("")]
		public void RegisterClientScriptInclude(Type type, string resourceName)
		{
			ResourceType type2 = ResourceType.Other;
			if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extnet"))
			{
				type2 = ResourceType.ExtNet;
			}
			else if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extjs"))
			{
				type2 = ResourceType.ExtJS;
			}
			string resourceUrl = this.GetResourceUrl(new ResourceDescriptor(type2, this, ResourceLocationType.Embedded, resourceName, type));
			if (resourceUrl.IsNotEmpty())
			{
				this.RegisterClientScriptInclude(resourceName, resourceUrl, false);
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="type"></param>
		/// <param name="resourceName"></param>
		/// <param name="force"></param>
		// Token: 0x060009BA RID: 2490 RVA: 0x00015E74 File Offset: 0x00014074
		[Description("")]
		public void RegisterClientScriptInclude(Type type, string resourceName, bool force)
		{
			ResourceType type2 = ResourceType.Other;
			if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extnet"))
			{
				type2 = ResourceType.ExtNet;
			}
			else if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extjs"))
			{
				type2 = ResourceType.ExtJS;
			}
			string resourceUrl = this.GetResourceUrl(new ResourceDescriptor(type2, this, ResourceLocationType.Embedded, resourceName, type));
			if (resourceUrl.IsNotEmpty())
			{
				this.RegisterClientScriptInclude(resourceName, resourceUrl, force);
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="key"></param>
		/// <param name="url"></param>
		// Token: 0x060009BB RID: 2491 RVA: 0x00015EC5 File Offset: 0x000140C5
		[Description("")]
		public void RegisterClientScriptInclude(string key, string url)
		{
			this.RegisterClientScriptInclude(key, url, false);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="key"></param>
		/// <param name="url"></param>
		/// <param name="force"></param>
		// Token: 0x060009BC RID: 2492 RVA: 0x00015ED0 File Offset: 0x000140D0
		[Description("")]
		public void RegisterClientScriptInclude(string key, string url, bool force)
		{
			if (!this.IsClientScriptIncludeRegistered(key))
			{
				if (!X.IsAjaxRequest)
				{
					this.clientScriptIncludeBag.Add(key, this.ResolveUrlLink(url));
					return;
				}
				this.RegisterClientScriptIncludeInternal(key, url, force);
			}
		}

		// Token: 0x060009BD RID: 2493 RVA: 0x00015EFF File Offset: 0x000140FF
		internal bool IsClientScriptIncludeInternalRegistered(string key)
		{
			return this.clientScriptIncludeInternalBag.ContainsKey(key) || this.clientScriptIncludeBag.ContainsKey(key);
		}

		// Token: 0x170001F5 RID: 501
		// (get) Token: 0x060009BE RID: 2494 RVA: 0x00015F1D File Offset: 0x0001411D
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		internal InsertOrderedDictionary<string, string> ClientScriptIncludeInternalBag
		{
			get
			{
				return this.clientScriptIncludeInternalBag;
			}
		}

		// Token: 0x060009BF RID: 2495 RVA: 0x00015F25 File Offset: 0x00014125
		internal void RegisterClientScriptIncludeInternal(string resourceName)
		{
			this.RegisterClientScriptIncludeInternal(base.GetType(), resourceName, false);
		}

		// Token: 0x060009C0 RID: 2496 RVA: 0x00015F35 File Offset: 0x00014135
		internal void RegisterClientScriptIncludeInternal(string resourceName, bool force)
		{
			this.RegisterClientScriptIncludeInternal(base.GetType(), resourceName);
		}

		// Token: 0x060009C1 RID: 2497 RVA: 0x00015F44 File Offset: 0x00014144
		internal void RegisterClientScriptIncludeInternal(Type type, string resourceName)
		{
			ResourceType type2 = ResourceType.Other;
			if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extnet"))
			{
				type2 = ResourceType.ExtNet;
			}
			else if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extjs"))
			{
				type2 = ResourceType.ExtJS;
			}
			string resourceUrl = this.GetResourceUrl(new ResourceDescriptor(type2, this, ResourceLocationType.Embedded, resourceName, type));
			if (resourceUrl.IsNotEmpty())
			{
				this.RegisterClientScriptIncludeInternal(resourceName, resourceUrl, false);
			}
		}

		// Token: 0x060009C2 RID: 2498 RVA: 0x00015F98 File Offset: 0x00014198
		internal void RegisterClientScriptIncludeInternal(Type type, string resourceName, bool force)
		{
			ResourceType type2 = ResourceType.Other;
			if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extnet"))
			{
				type2 = ResourceType.ExtNet;
			}
			else if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extjs"))
			{
				type2 = ResourceType.ExtJS;
			}
			string resourceUrl = this.GetResourceUrl(new ResourceDescriptor(type2, this, ResourceLocationType.Embedded, resourceName, type));
			if (resourceUrl.IsNotEmpty())
			{
				this.RegisterClientScriptIncludeInternal(resourceName, resourceUrl, force);
			}
		}

		// Token: 0x060009C3 RID: 2499 RVA: 0x00015FE9 File Offset: 0x000141E9
		internal void RegisterClientScriptIncludeInternal(string key, string url)
		{
			this.RegisterClientScriptIncludeInternal(key, url, false);
		}

		// Token: 0x060009C4 RID: 2500 RVA: 0x00015FF4 File Offset: 0x000141F4
		internal void RegisterClientScriptIncludeInternal(string key, string url, bool force)
		{
			if (!this.IsClientScriptIncludeInternalRegistered(key))
			{
				this.clientScriptIncludeInternalBag.Add(key, (force ? "_force_" : "") + this.ResolveUrlLink(url));
			}
		}

		// Token: 0x060009C5 RID: 2501 RVA: 0x00016026 File Offset: 0x00014226
		internal bool IsClientStyleBlockRegistered(string key)
		{
			return this.clientStyleBlockBag.ContainsKey(key);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001F6 RID: 502
		// (get) Token: 0x060009C6 RID: 2502 RVA: 0x00016034 File Offset: 0x00014234
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public InsertOrderedDictionary<string, string> ClientStyleBlockBag
		{
			get
			{
				return this.clientStyleBlockBag;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="resourceName"></param>
		// Token: 0x060009C7 RID: 2503 RVA: 0x0001603C File Offset: 0x0001423C
		[Description("")]
		public void RegisterClientStyleBlock(string resourceName)
		{
			this.RegisterClientStyleBlock(base.GetType(), resourceName);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="type"></param>
		/// <param name="resourceName"></param>
		// Token: 0x060009C8 RID: 2504 RVA: 0x0001604B File Offset: 0x0001424B
		[Description("")]
		public void RegisterClientStyleBlock(Type type, string resourceName)
		{
			this.RegisterClientStyleBlock(resourceName, this.GetWebResourceAsString(type, resourceName));
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="key"></param>
		/// <param name="styles"></param>
		// Token: 0x060009C9 RID: 2505 RVA: 0x0001605C File Offset: 0x0001425C
		[Description("")]
		public void RegisterClientStyleBlock(string key, string styles)
		{
			if (!this.IsClientStyleBlockRegistered(key))
			{
				if (!X.IsAjaxRequest)
				{
					this.clientStyleBlockBag.Add(key, styles);
					return;
				}
				this.Call("registerCssClass", new object[]
				{
					key,
					styles
				});
			}
		}

		// Token: 0x060009CA RID: 2506 RVA: 0x00016095 File Offset: 0x00014295
		internal bool IsClientStyleIncludeRegistered(string key)
		{
			return this.clientStyleIncludeBag.ContainsKey(key);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001F7 RID: 503
		// (get) Token: 0x060009CB RID: 2507 RVA: 0x000160A3 File Offset: 0x000142A3
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public InsertOrderedDictionary<string, string> ClientStyleIncludeBag
		{
			get
			{
				return this.clientStyleIncludeBag;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="resourceName"></param>
		// Token: 0x060009CC RID: 2508 RVA: 0x000160AB File Offset: 0x000142AB
		[Description("")]
		public void RegisterClientStyleInclude(string resourceName)
		{
			this.RegisterClientStyleInclude(base.GetType(), resourceName);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="type"></param>
		/// <param name="resourceName"></param>
		// Token: 0x060009CD RID: 2509 RVA: 0x000160BC File Offset: 0x000142BC
		[Description("")]
		public void RegisterClientStyleInclude(Type type, string resourceName)
		{
			ResourceType type2 = ResourceType.Other;
			if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extnet"))
			{
				type2 = ResourceType.ExtNet;
			}
			else if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extjs"))
			{
				type2 = ResourceType.ExtJS;
			}
			string resourceUrl = this.GetResourceUrl(new ResourceDescriptor(type2, this, ResourceLocationType.Embedded, resourceName, type));
			if (resourceUrl.IsNotEmpty())
			{
				this.RegisterClientStyleInclude(resourceName, resourceUrl);
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="key"></param>
		/// <param name="url"></param>
		// Token: 0x060009CE RID: 2510 RVA: 0x0001610C File Offset: 0x0001430C
		[Description("")]
		public void RegisterClientStyleInclude(string key, string url)
		{
			if (!this.IsClientStyleIncludeRegistered(key))
			{
				this.clientStyleIncludeBag.Add(key, this.ResolveUrlLink(url));
			}
		}

		// Token: 0x060009CF RID: 2511 RVA: 0x0001612A File Offset: 0x0001432A
		internal bool IsClientStyleIncludeInternalRegistered(string key)
		{
			return this.clientStyleIncludeInternalBag.ContainsKey(key);
		}

		// Token: 0x060009D0 RID: 2512 RVA: 0x00016138 File Offset: 0x00014338
		internal bool IsThemeIncludeInternalRegistered(string key)
		{
			return this.themeIncludeInternalBag.ContainsKey(key);
		}

		// Token: 0x170001F8 RID: 504
		// (get) Token: 0x060009D1 RID: 2513 RVA: 0x00016146 File Offset: 0x00014346
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		internal InsertOrderedDictionary<string, string> ClientStyleIncludeInternalBag
		{
			get
			{
				return this.clientStyleIncludeInternalBag;
			}
		}

		// Token: 0x170001F9 RID: 505
		// (get) Token: 0x060009D2 RID: 2514 RVA: 0x0001614E File Offset: 0x0001434E
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		internal InsertOrderedDictionary<string, string> ThemeIncludeInternalBag
		{
			get
			{
				return this.themeIncludeInternalBag;
			}
		}

		// Token: 0x060009D3 RID: 2515 RVA: 0x00016156 File Offset: 0x00014356
		internal void RegisterClientStyleIncludeInternal(string resourceName)
		{
			this.RegisterClientStyleIncludeInternal(base.GetType(), resourceName);
		}

		// Token: 0x060009D4 RID: 2516 RVA: 0x00016168 File Offset: 0x00014368
		internal void RegisterClientStyleIncludeInternal(Type type, string resourceName)
		{
			ResourceType type2 = ResourceType.Other;
			if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extnet"))
			{
				type2 = ResourceType.ExtNet;
			}
			else if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extjs"))
			{
				type2 = ResourceType.ExtJS;
			}
			string resourceUrl = this.GetResourceUrl(new ResourceDescriptor(type2, this, ResourceLocationType.Embedded, resourceName, type));
			if (resourceUrl.IsNotEmpty())
			{
				this.RegisterClientStyleIncludeInternal(resourceName, resourceUrl);
			}
		}

		// Token: 0x060009D5 RID: 2517 RVA: 0x000161B8 File Offset: 0x000143B8
		internal void RegisterClientStyleIncludeInternal(string key, string url)
		{
			if (!this.IsClientStyleIncludeInternalRegistered(key))
			{
				this.clientStyleIncludeInternalBag.Add(key, this.ResolveUrlLink(url));
			}
		}

		// Token: 0x060009D6 RID: 2518 RVA: 0x000161D8 File Offset: 0x000143D8
		internal void RegisterThemeIncludeInternal(Type type, string resourceName)
		{
			ResourceType type2 = ResourceType.Other;
			if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extnet"))
			{
				type2 = ResourceType.ExtNet;
			}
			else if (resourceName.StartsWith("Ext.Net.Build.Ext.Net.extjs"))
			{
				type2 = ResourceType.ExtJS;
			}
			string resourceUrl = this.GetResourceUrl(new ResourceDescriptor(type2, this, ResourceLocationType.Embedded, resourceName, type));
			if (resourceUrl.IsNotEmpty())
			{
				this.RegisterThemeIncludeInternal(resourceName, resourceUrl);
			}
		}

		// Token: 0x060009D7 RID: 2519 RVA: 0x00016228 File Offset: 0x00014428
		internal void RegisterThemeIncludeInternal(string key, string url)
		{
			if (!this.IsThemeIncludeInternalRegistered(key))
			{
				this.themeIncludeInternalBag.Add(key, this.ResolveUrlLink(url));
			}
		}

		// Token: 0x170001FA RID: 506
		// (get) Token: 0x060009D8 RID: 2520 RVA: 0x00016246 File Offset: 0x00014446
		internal static List<string> Locales
		{
			get
			{
				if (ResourceManager.locales == null)
				{
					ResourceManager.locales = new List<string>("af bg ca cs da de el-GR en en-AU en-GB es et fa fi fr fr-CA he hr hu id it ja ko lt lv mk nl no nn-NO pl pt pt-BR pt-PT ro ru sk sl sr sr-Cyrl-CS sv-SE th tr uk vi zh-CN zh-TW".Split(new char[]
					{
						' '
					}));
				}
				return ResourceManager.locales;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001FB RID: 507
		// (get) Token: 0x060009D9 RID: 2521 RVA: 0x00016274 File Offset: 0x00014474
		[Description("")]
		public static List<CultureInfo> SupportedCultures
		{
			get
			{
				if (ResourceManager.supportedCultures == null)
				{
					List<CultureInfo> list = new List<CultureInfo>(ResourceManager.Locales.Count);
					foreach (string name in ResourceManager.Locales)
					{
						list.Add(new CultureInfo(name));
					}
					ResourceManager.supportedCultures = list;
				}
				return ResourceManager.supportedCultures;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="culture"></param>
		/// <returns></returns>
		// Token: 0x060009DA RID: 2522 RVA: 0x000162F0 File Offset: 0x000144F0
		[Description("")]
		public static bool IsSupportedCulture(CultureInfo culture)
		{
			bool flag;
			return ResourceManager.IsSupportedCulture(culture, out flag);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="culture"></param>
		/// <param name="isParentSupported"></param>
		/// <returns></returns>
		// Token: 0x060009DB RID: 2523 RVA: 0x00016308 File Offset: 0x00014508
		[Description("")]
		public static bool IsSupportedCulture(CultureInfo culture, out bool isParentSupported)
		{
			string item = culture.ToString();
			string item2 = culture.IsNeutralCulture ? culture.ToString() : culture.Parent.ToString();
			bool flag = ResourceManager.Locales.Contains(item);
			bool flag2 = ResourceManager.Locales.Contains(item2);
			isParentSupported = (!flag && flag2);
			return flag || flag2;
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="code"></param>
		/// <returns></returns>
		// Token: 0x060009DC RID: 2524 RVA: 0x0001635C File Offset: 0x0001455C
		[Description("")]
		public static bool IsSupportedCulture(string code)
		{
			bool flag;
			return ResourceManager.IsSupportedCulture(code, out flag);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="code"></param>
		/// <param name="isParentSupported"></param>
		/// <returns></returns>
		// Token: 0x060009DD RID: 2525 RVA: 0x00016374 File Offset: 0x00014574
		[Description("")]
		public static bool IsSupportedCulture(string code, out bool isParentSupported)
		{
			isParentSupported = false;
			if (code == "Invariant")
			{
				return false;
			}
			bool result;
			try
			{
				result = ResourceManager.IsSupportedCulture(new CultureInfo(code), out isParentSupported);
			}
			catch (ArgumentException)
			{
				result = false;
			}
			return result;
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x060009DE RID: 2526 RVA: 0x000163BC File Offset: 0x000145BC
		public ResourceManager()
		{
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="copy"></param>
		// Token: 0x060009DF RID: 2527 RVA: 0x000164C8 File Offset: 0x000146C8
		public ResourceManager(bool copy)
		{
			if (copy)
			{
				ResourceManager instance = ResourceManager.GetInstance();
				if (instance != null)
				{
					this.Namespace = instance.Namespace;
					this.DirectEventUrl = instance.DirectEventUrl;
					this.AjaxViewStateMode = instance.AjaxViewStateMode;
					this.Locale = instance.Locale;
					this.DirectMethodNamespace = instance.DirectMethodNamespace;
				}
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001FC RID: 508
		// (get) Token: 0x060009E0 RID: 2528 RVA: 0x0001661C File Offset: 0x0001481C
		[Browsable(false)]
		[EditorBrowsable(EditorBrowsableState.Never)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		public override ConfigOptionsCollection ConfigOptions
		{
			get
			{
				ConfigOptionsCollection configOptions = base.ConfigOptions;
				configOptions.Add("ajaxTimeout", new ConfigOption("ajaxTimeout", new SerializationOptions("ajaxTimeout"), 30000, this.AjaxTimeout));
				configOptions.Add("configIDProxy", new ConfigOption("configIDProxy", new SerializationOptions("id", JsonMode.Ignore), "", this.ConfigIDProxy));
				configOptions.Add("uniqueID", new ConfigOption("uniqueID", new SerializationOptions("id"), "", this.UniqueID));
				configOptions.Add("cdnPath", new ConfigOption("cdnPathProxy", new SerializationOptions("cdnPath"), "", this.CDNPathProxy));
				configOptions.Add("resourcePath", new ConfigOption("resourcePathProxy", new SerializationOptions("resourcePath"), "", this.ResourcePathProxy));
				configOptions.Add("directEventDurationMessages", new ConfigOption("directEventDurationMessages", new SerializationOptions("directEventDurationMessages", JsonMode.AlwaysArray), null, this.DirectEventDurationMessages));
				configOptions.Add("directEventForbidDurationMessages", new ConfigOption("directEventForbidDurationMessages", new SerializationOptions("directEventForbidDurationMessages"), null, this.DirectEventForbidDurationMessages));
				configOptions.Add("directEventShowDurationMessages", new ConfigOption("directEventShowDurationMessages", new SerializationOptions("directEventShowDurationMessages"), null, this.DirectEventShowDurationMessages));
				configOptions.Add("directEventUrlProxy", new ConfigOption("directEventUrlProxy", new SerializationOptions("url"), "", this.DirectEventUrlProxy));
				configOptions.Add("enableAria", new ConfigOption("enableAria", new SerializationOptions("enableAria"), null, this.EnableAria));
				configOptions.Add("enableAriaButtons", new ConfigOption("enableAriaButtons", new SerializationOptions("enableAriaButtons"), null, this.EnableAriaButtons));
				configOptions.Add("enableAriaPanels", new ConfigOption("enableAriaPanels", new SerializationOptions("enableAriaPanels"), null, this.EnableAriaPanels));
				configOptions.Add("enableKeyboardMode", new ConfigOption("enableKeyboardMode", new SerializationOptions("enableKeyboardMode"), null, this.EnableKeyboardMode));
				configOptions.Add("glyphFontFamily", new ConfigOption("glyphFontFamily", new SerializationOptions("glyphFontFamily"), "", this.GlyphFontFamily));
				configOptions.Add("quickTips", new ConfigOption("quickTips", null, true, this.QuickTips));
				configOptions.Add("submitDisabled", new ConfigOption("submitDisabled", null, true, this.SubmitDisabled));
				configOptions.Add("formIDProxy", new ConfigOption("formIDProxy", new SerializationOptions("aspForm"), null, this.FormIDProxy));
				configOptions.Add("isMVC", new ConfigOption("isMVC", new SerializationOptions("isMVC"), false, this.IsMVC));
				configOptions.Add("themeProxy", new ConfigOption("themeProxy", new SerializationOptions("theme"), "classic", this.ThemeProxy));
				configOptions.Add("namespace", new ConfigOption("namespace", new SerializationOptions("ns", JsonMode.Raw), "[\"App\"]", this.RegisteredNS));
				configOptions.Add("applicationName", new ConfigOption("applicationName", new SerializationOptions("appName"), "", this.ApplicationName));
				configOptions.Add("registeredIcons", new ConfigOption("registeredIcons", new SerializationOptions("icons", JsonMode.Raw), "", this.RegisteredIcons));
				configOptions.Add("rTL", new ConfigOption("rTL", new SerializationOptions("rtl"), false, this.RTL));
				configOptions.Add("globalEvents", new ConfigOption("globalEvents", new SerializationOptions("globalEvents", JsonMode.Object), null, this.GlobalEvents));
				configOptions.Add("locale", new ConfigOption("locale", new SerializationOptions("locale"), "", this.Locale));
				return configOptions;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001FD RID: 509
		// (get) Token: 0x060009E1 RID: 2529 RVA: 0x00016A5A File Offset: 0x00014C5A
		// (set) Token: 0x060009E2 RID: 2530 RVA: 0x00016A71 File Offset: 0x00014C71
		[Meta]
		[DefaultValue("")]
		[Category("2. ResourceManager")]
		[Description("")]
		public virtual string FormID
		{
			get
			{
				return base.State.Get<string>("FormID", "");
			}
			set
			{
				base.State.Set("FormID", value);
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001FE RID: 510
		// (get) Token: 0x060009E3 RID: 2531 RVA: 0x00016A84 File Offset: 0x00014C84
		[ConfigOption("aspForm")]
		[DefaultValue(null)]
		protected string FormIDProxy
		{
			get
			{
				if (this.FormID.IsNotEmpty())
				{
					return this.FormID;
				}
				if (this.Page == null || this.Page.Form == null)
				{
					return null;
				}
				return this.Page.Form.ClientID;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="e"></param>
		// Token: 0x060009E4 RID: 2532 RVA: 0x00016AC4 File Offset: 0x00014CC4
		[Description("")]
		protected override void OnPreRender(EventArgs e)
		{
			base.OnPreRender(e);
			if (base.DesignMode)
			{
				return;
			}
			this.RegisterNS(this.ClientNamespace);
			if (!RequestManager.IsAjaxRequest && !this.isValidationFixRegistered && this.Page.Form != null)
			{
				List<BaseValidator> list = ControlUtils.FindChildControls<BaseValidator>(this.Page.Form);
				foreach (BaseValidator baseValidator in list)
				{
					if (baseValidator.Visible && baseValidator.Enabled && ControlUtils.FindControl(this, baseValidator.ControlToValidate) is BaseControl)
					{
						this.AddScript("document.getElementById(\"".ConcatWith(new object[]
						{
							baseValidator.ClientID,
							"\").enabled=true;"
						}));
						this.isValidationFixRegistered = true;
					}
				}
				if (this.isValidationFixRegistered)
				{
					this.AddScript("window.ValidatorOnLoad();");
				}
			}
			foreach (DirectEvent directEvent in this.CustomDirectEvents)
			{
				if (directEvent.Target.IsNotEmpty())
				{
					this.CheckClientClick(TokenUtils.ExtractIDs(directEvent.Target));
				}
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="writer"></param>
		// Token: 0x060009E5 RID: 2533 RVA: 0x00016C18 File Offset: 0x00014E18
		[Description("")]
		protected override void Render(HtmlTextWriter writer)
		{
			this.CheckLicense(new bool?(true));
			if (this.StartupMask != null && !X.IsAjaxRequest)
			{
				this.RegisterClientStyleBlock("startupMask", this.StartupMask.BuildCss());
				this.RegisterClientScriptBlock("startupMask", this.StartupMask.BuildScript());
				writer.Write(this.StartupMask.BuildHtml());
			}
			base.Render(writer);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x170001FF RID: 511
		// (get) Token: 0x060009E6 RID: 2534 RVA: 0x00016C85 File Offset: 0x00014E85
		// (set) Token: 0x060009E7 RID: 2535 RVA: 0x00016C8D File Offset: 0x00014E8D
		protected virtual bool HasLoadPostData { get; set; }

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000200 RID: 512
		// (get) Token: 0x060009E8 RID: 2536 RVA: 0x00016C96 File Offset: 0x00014E96
		// (set) Token: 0x060009E9 RID: 2537 RVA: 0x00016C9E File Offset: 0x00014E9E
		bool IXPostBackDataHandler.HasLoadPostData
		{
			get
			{
				return this.HasLoadPostData;
			}
			set
			{
				this.HasLoadPostData = value;
			}
		}

		// Token: 0x060009EA RID: 2538 RVA: 0x00005854 File Offset: 0x00003A54
		void IPostBackDataHandler.RaisePostDataChangedEvent()
		{
		}

		/// <summary>
		/// The message to display in the Window unload confirm dialog. Used in conjunction with WindowUnload Listener.
		/// </summary>
		// Token: 0x17000201 RID: 513
		// (get) Token: 0x060009EB RID: 2539 RVA: 0x00016CA7 File Offset: 0x00014EA7
		// (set) Token: 0x060009EC RID: 2540 RVA: 0x00016CBE File Offset: 0x00014EBE
		[Category("1. XControl")]
		[DefaultValue(" ")]
		[Description("The message to display in the Window unload confirm dialog. Used in conjunction with WindowUnload Listener.")]
		public virtual string WindowUnloadMsg
		{
			get
			{
				return base.State.Get<string>("WindowUnloadMsg", " ");
			}
			set
			{
				base.State.Set("WindowUnloadMsg", value);
			}
		}

		/// <summary>
		/// Hide the ResourceManager at Design Time.
		/// </summary>
		// Token: 0x17000202 RID: 514
		// (get) Token: 0x060009ED RID: 2541 RVA: 0x00016CD1 File Offset: 0x00014ED1
		// (set) Token: 0x060009EE RID: 2542 RVA: 0x00016CD9 File Offset: 0x00014ED9
		[Category("Design Time")]
		[DefaultValue(false)]
		[Description("Hide the ResourceManager at Design Time.")]
		public virtual bool HideInDesign
		{
			get
			{
				return this.hideInDesign;
			}
			set
			{
				this.hideInDesign = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="e"></param>
		// Token: 0x060009EF RID: 2543 RVA: 0x00016CE4 File Offset: 0x00014EE4
		[Description("")]
		protected override void OnInit(EventArgs e)
		{
			base.OnInit(e);
			if (!base.DesignMode)
			{
				ResourceManager instance = ResourceManager.GetInstance(this.Page);
				if (this.DisableViewState)
				{
					try
					{
						this.Page.EnableViewState = false;
						this.Page.EnableEventValidation = false;
					}
					catch (Exception)
					{
					}
				}
				if (instance != null && !base.DesignMode)
				{
					throw new InvalidOperationException("Only one ResourceManager is required per Page.");
				}
				this.Page.Items[typeof(ResourceManager)] = this;
				if (!this.IsMVC)
				{
					this.Page.ClientScript.GetPostBackEventReference(this, "");
				}
				else
				{
					HttpContext.Current.Items[typeof(ResourceManager)] = this;
				}
				foreach (BaseItem baseItem in BaseItem.InstancesCache)
				{
					if (!ResourceManager.IsMono() || baseItem.AutoDataBind)
					{
						baseItem.RegisterDataBinding();
					}
				}
				BaseItem.ClearCache();
				if (!RequestManager.IsAjaxRequest)
				{
					this.Page.PreRenderComplete += this.Page_PreRenderComplete;
				}
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="sender"></param>
		/// <param name="e"></param>
		// Token: 0x060009F0 RID: 2544 RVA: 0x00016E24 File Offset: 0x00015024
		protected virtual void Page_PreRenderComplete(object sender, EventArgs e)
		{
			if (base.DesignMode)
			{
				return;
			}
			this.CheckLicense(new bool?(false));
		}

		/// <summary>
		/// Remove ResourceManager from the Page.
		/// </summary>
		// Token: 0x060009F1 RID: 2545 RVA: 0x00016E3C File Offset: 0x0001503C
		public void Unregister()
		{
			if (this.Page != null)
			{
				this.Page.Items[typeof(ResourceManager)] = null;
				HttpContext.Current.Items[typeof(ResourceManager)] = null;
				this.Page.PreRenderComplete -= this.Page_PreRenderComplete;
			}
		}

		// Token: 0x060009F2 RID: 2546 RVA: 0x00016EA0 File Offset: 0x000150A0
		internal void BaseRenderAction()
		{
			if (base.DesignMode)
			{
				return;
			}
			if ((!this.IsInHead || this.ResourcePlaceHolder != null || this.ScriptFilesContainer != null || this.StyleContainer != null) && this.IsNeedRender)
			{
				this.AddStyleItem("{0}_StyleBlock".FormatWith(this.ClientID), this.BuildStyleBlock(), true);
				this.AddStyleItem("{0}_Styles".FormatWith(this.ClientID), this.BuildStyles(), true);
				this.AddScriptItem("{0}_linbreak".FormatWith(this.ClientID), "\n", false);
				if (!base.DesignMode)
				{
					if (!RequestManager.IsMicrosoftAjaxRequest)
					{
						this.AddScriptFilesItem("{0}_Scripts".FormatWith(this.ClientID), this.BuildLicensed(false, null), false);
						this.AddScriptFilesItem("{0}_f_linbreak".FormatWith(this.ClientID), "\n", false);
					}
					else
					{
						this.AddScript("{0}_Scripts".FormatWith(this.ClientID), this.BuildLicensed(false, null));
					}
					if (this.InitScriptMode != InitScriptMode.Inline && !RequestManager.IsMicrosoftAjaxRequest)
					{
						this.AddScript("{0}_ScriptBlock".FormatWith(this.ClientID), this.BuildScriptBlock(false));
					}
					else
					{
						this.AddScript("{0}_ScriptBlock".FormatWith(this.ClientID), this.BuildScriptBlock());
					}
				}
				this.hasRendered = true;
			}
		}

		// Token: 0x060009F3 RID: 2547 RVA: 0x00017008 File Offset: 0x00015208
		internal void RenderAction(HtmlTextWriter writer)
		{
			if (base.DesignMode)
			{
				return;
			}
			if (!this.IsMVC)
			{
				this.Page.ClientScript.RegisterForEventValidation(this.UniqueID);
			}
			if (this.hasRendered || !this.IsNeedRender)
			{
				if (!base.IsSelfRender && !base.IsDynamic)
				{
					bool flag = this.ScriptFilesContainer != null || this.ResourcePlaceHolder != null;
					if (this.scriptFilesBuilder.Length > 0)
					{
						writer.Write(Net.CreateToken(typeof(ItemTag), new Dictionary<string, string>
						{
							{
								flag ? "ref" : "selector",
								flag ? "ext.net.initscriptfiles" : "headstart"
							},
							{
								"index",
								"20"
							}
						}, this.scriptFilesBuilder.ToString()));
					}
					if (this.scriptBuilder.Length > 0)
					{
						if (this.InitScriptMode != InitScriptMode.Inline && !RequestManager.IsMicrosoftAjaxRequest)
						{
							string text = Guid.NewGuid().ToString("N");
							writer.Write(Net.CreateToken(typeof(ItemTag), new Dictionary<string, string>
							{
								{
									flag ? "ref" : "selector",
									flag ? "ext.net.initscriptfiles" : "headstart"
								},
								{
									"key",
									text
								},
								{
									"index",
									"30"
								},
								{
									"url",
									this.ResolveUrlLink("~/extnet/extnet-init-js/ext.axd?" + text)
								}
							}, this.scriptBuilder.ToString()));
							if (!HttpContext.Current.Items.Contains("Ext.Net.LinkedModeActive"))
							{
								HttpContext.Current.Items.Add("Ext.Net.LinkedModeActive", new object());
							}
						}
						else
						{
							writer.Write(Net.CreateToken(typeof(ItemTag), new Dictionary<string, string>
							{
								{
									(this.ResourcePlaceHolder != null) ? "ref" : "selector",
									(this.ResourcePlaceHolder != null) ? "ext.net.initscript" : "headend"
								}
							}, this.scriptBuilder.ToString()));
						}
					}
					if (this.styleBuilder.Length > 0)
					{
						writer.Write(Net.CreateToken(typeof(ItemTag), new Dictionary<string, string>
						{
							{
								(this.StyleContainer != null) ? "ref" : "selector",
								(this.StyleContainer != null) ? "ext.net.initstyle" : "headstart"
							},
							{
								"index",
								"10"
							}
						}, this.styleBuilder.ToString()));
					}
					if (this.scriptBuilder.Length > 0 || this.scriptFilesBuilder.Length > 0 || this.styleBuilder.Length > 0)
					{
						writer.Write(ResourceManager.WarningTemplate);
					}
					if (!RequestManager.IsMicrosoftAjaxRequest)
					{
						if (this.DisableViewState && !this.IsMVC)
						{
							writer.Write(ResourceManager.ViewStateToken);
							writer.Write(ResourceManager.InputsToken);
							writer.Write(ResourceManager.PostBackMethodToken);
							writer.Write(ResourceManager.RemoveBlocksToken);
						}
						writer.Write(ResourceManager.RemoveLeadingEmptyLines);
						writer.Write(ResourceManager.RemoveLeadingEmptyLinesAfterForm);
					}
				}
				return;
			}
			if (!RequestManager.IsAjaxRequest)
			{
				writer.Write(this.BuildAll());
				return;
			}
			HttpResponse response = HttpContext.Current.Response;
			if (RequestManager.IsAjaxRequest && response.StatusCode == 302)
			{
				string str = response.RedirectLocation.Replace("\\", "\\\\").Replace("'", "\\'");
				response.RedirectLocation = "";
				response.Clear();
				response.StatusCode = 200;
				this.AddScript("redirect", "window.location='" + str + "';");
			}
			writer.Write("<Ext.Net.Direct.Response>");
			if (this.ClientStyleIncludeInternalBag.Count > 0 || this.ClientScriptIncludeInternalBag.Count > 0)
			{
				StringBuilder stringBuilder = new StringBuilder();
				stringBuilder.Append("Ext.net.ResourceMgr.load([");
				bool flag2 = false;
				foreach (KeyValuePair<string, string> keyValuePair in this.ClientScriptIncludeInternalBag)
				{
					if (flag2)
					{
						stringBuilder.Append(",");
					}
					bool flag3 = false;
					string text2 = keyValuePair.Value;
					if (text2.StartsWith("_force_"))
					{
						text2 = text2.Substring(7);
						flag3 = true;
					}
					flag2 = true;
					stringBuilder.Append("{url:").Append(JSON.Serialize(text2));
					if (flag3)
					{
						stringBuilder.Append(",force:true");
					}
					stringBuilder.Append("}");
				}
				foreach (KeyValuePair<string, string> keyValuePair2 in this.ClientStyleIncludeInternalBag)
				{
					if (flag2)
					{
						stringBuilder.Append(",");
					}
					flag2 = true;
					stringBuilder.Append("{mode:\"css\",url:").Append(JSON.Serialize(keyValuePair2.Value)).Append("}");
				}
				stringBuilder.Append("], function(){");
				stringBuilder.Append(this.BuildScriptBlock(false));
				stringBuilder.Append("});");
				writer.Write(stringBuilder.ToString());
			}
			else
			{
				writer.Write(this.BuildScriptBlock(false));
			}
			writer.Write("</Ext.Net.Direct.Response>");
		}

		// Token: 0x17000203 RID: 515
		// (get) Token: 0x060009F4 RID: 2548 RVA: 0x00017568 File Offset: 0x00015768
		internal virtual bool IsNeedRender
		{
			get
			{
				return !base.DesignMode && !base.IsDynamic;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="script"></param>
		// Token: 0x060009F5 RID: 2549 RVA: 0x00017580 File Offset: 0x00015780
		[Description("")]
		public static void AddInstanceScript(string script)
		{
			StringBuilder stringBuilder = (StringBuilder)(HttpContext.Current.Items["Ext.Net.ResourceMgr.InstanceScript"] ?? new StringBuilder());
			HttpContext.Current.Items["Ext.Net.ResourceMgr.InstanceScript"] = stringBuilder.Append(script);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="script"></param>
		// Token: 0x060009F6 RID: 2550 RVA: 0x000175CC File Offset: 0x000157CC
		[Description("")]
		public static void AddBeforeInitScript(string script)
		{
			StringBuilder stringBuilder = (StringBuilder)(HttpContext.Current.Items["Ext.Net.ResourceMgr.BeforeInitScript"] ?? new StringBuilder());
			HttpContext.Current.Items["Ext.Net.ResourceMgr.BeforeInitScript"] = stringBuilder.Append(script);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="template"></param>
		/// <param name="args"></param>
		// Token: 0x060009F7 RID: 2551 RVA: 0x00017617 File Offset: 0x00015817
		[Description("")]
		public static void AddInstanceScript(string template, params object[] args)
		{
			ResourceManager.AddInstanceScript((args != null) ? template.FormatWith(args) : template);
		}

		/// <summary>
		///
		/// </summary>
		/// <returns></returns>
		// Token: 0x060009F8 RID: 2552 RVA: 0x0001762B File Offset: 0x0001582B
		public static string GetInstanceScript()
		{
			return ((StringBuilder)(HttpContext.Current.Items["Ext.Net.ResourceMgr.InstanceScript"] ?? new StringBuilder())).ToString();
		}

		/// <summary>
		///
		/// </summary>
		/// <returns></returns>
		// Token: 0x060009F9 RID: 2553 RVA: 0x00017654 File Offset: 0x00015854
		public static string GetBeforeInitScript(bool clear = false)
		{
			string result = ((StringBuilder)(HttpContext.Current.Items["Ext.Net.ResourceMgr.BeforeInitScript"] ?? new StringBuilder())).ToString();
			if (clear)
			{
				HttpContext.Current.Items["Ext.Net.ResourceMgr.BeforeInitScript"] = null;
			}
			return result;
		}

		// Token: 0x060009FA RID: 2554 RVA: 0x000176A4 File Offset: 0x000158A4
		internal void RegisterDirectEvents()
		{
			if (RequestManager.IsAjaxRequest)
			{
				return;
			}
			foreach (DirectEvent directEvent in this.CustomDirectEvents)
			{
				string text = new ClientConfig().SerializeInternal(directEvent, directEvent.Owner);
				if (directEvent.Target.IsEmpty())
				{
					throw new InvalidOperationException("The Target should be defined for each DirectEvent.");
				}
				string text2 = "";
				Control control = ControlUtils.FindControl(this, directEvent.Target);
				if (control != null)
				{
					text2 = ((control is Observable) ? control.ClientID : "Ext.get(\"".ConcatWith(new object[]
					{
						control.ClientID,
						"\")"
					}));
				}
				else
				{
					string text3 = TokenUtils.ParseAndNormalize(directEvent.Target, this);
					text2 = (text2.StartsWith("Ext.get(") ? text3 : "Ext.get(".ConcatWith(new object[]
					{
						text3,
						")"
					}));
				}
				StringBuilder stringBuilder = new StringBuilder(text.Length + 64);
				stringBuilder.Append(text);
				stringBuilder.Remove(stringBuilder.Length - 1, 1);
				stringBuilder.AppendFormat("{0}control:{1},eventType:\"{2}\"", (text.Length > 2) ? "," : "", text2, AjaxRequestType.Custom.ToString().ToLowerInvariant());
				if (directEvent.EventID != "Click")
				{
					stringBuilder.AppendFormat(",action:\"{0}\"", directEvent.EventID);
				}
				stringBuilder.Append("}");
				JFunction jfunction = new JFunction("var params=arguments;Ext.net.DirectEvent.request({0});".FormatWith(stringBuilder.ToString()));
				HandlerConfig listenerConfig = directEvent.GetListenerConfig();
				string text4 = (directEvent.Scope.IsEmpty() || directEvent.Scope == "this") ? "undefined" : directEvent.Scope;
				this.RegisterOnReadyScript("Ext.net.on(".ConcatWith(new object[]
				{
					text2,
					",\"",
					directEvent.EventName.IsEmpty() ? "click" : directEvent.EventName.ToLowerInvariant(),
					"\",",
					jfunction.ToScript(),
					",",
					text4,
					",\"ajax\",",
					listenerConfig.Serialize(),
					");"
				}));
			}
		}

		// Token: 0x060009FB RID: 2555 RVA: 0x0001791C File Offset: 0x00015B1C
		private void CheckClientClick(List<string> targets)
		{
			foreach (string id in targets)
			{
				Control control = ControlUtils.FindControl(this, id, true);
				if (control == null)
				{
					break;
				}
				PropertyInfo property = control.GetType().GetProperty("OnClientClick", typeof(string));
				if (property == null)
				{
					break;
				}
				string text = (property.GetValue(control, null) as string) ?? "";
				if (text.EndsWith("return false;"))
				{
					break;
				}
				property.SetValue(control, text.ConcatWith(new object[]
				{
					(text.IsNotEmpty() && !text.EndsWith(";")) ? ";" : "",
					"return false;"
				}), null);
			}
		}

		// Token: 0x060009FC RID: 2556 RVA: 0x00017A10 File Offset: 0x00015C10
		internal JFunction GetDirectEventJFunc(ComponentDirectEvent directEvent, string name)
		{
			string text = new ClientConfig().SerializeInternal(directEvent, directEvent.Owner);
			StringBuilder stringBuilder = new StringBuilder(text.Length + 64);
			stringBuilder.Append(text);
			stringBuilder.Remove(stringBuilder.Length - 1, 1);
			stringBuilder.AppendFormat("{0}control:{2},action:\"{1}\"", (text.Length > 2) ? "," : "", name, "\"-\"");
			stringBuilder.Append("}");
			return new JFunction("var params=arguments;Ext.net.DirectEvent.request(".ConcatWith(new object[]
			{
				stringBuilder.ToString(),
				");"
			}));
		}

		// Token: 0x060009FD RID: 2557 RVA: 0x00017AB0 File Offset: 0x00015CB0
		private void RegisterScriptManagerDirectEvents(ResourceManager manager, ResourceManager realManager)
		{
			if (!manager.DirectEvents.DocumentReady.IsDefault)
			{
				JFunction directEventJFunc = manager.GetDirectEventJFunc(manager.DirectEvents.DocumentReady, "DocumentReady");
				realManager.RegisterOnReadyScript(directEventJFunc.Handler);
			}
			if (!manager.DirectEvents.WindowScroll.IsDefault)
			{
				JFunction directEventJFunc2 = manager.GetDirectEventJFunc(manager.DirectEvents.WindowScroll, "WindowScroll");
				realManager.RegisterClientScriptBlock("{0}_WindowScroll".FormatWith(manager.ClientID), "Ext.getDoc().on(\"scroll\",function(e){{{0}}},window,{{buffer: 50}});".FormatWith(directEventJFunc2.ToScript()));
			}
			if (!manager.DirectEvents.WindowUnload.IsDefault)
			{
				JFunction directEventJFunc3 = manager.GetDirectEventJFunc(manager.DirectEvents.WindowUnload, "WindowUnload");
				directEventJFunc3.Args = new string[]
				{
					"e"
				};
				realManager.RegisterBeforeClientInitScript("Ext.getWin().on(\"beforeunload\",function(e){{var extnet_windowBeforeUnload={0}; extnet_windowBeforeUnload(e); e.browserEvent.returnValue=\"{1}\";}},window);".FormatWith(new object[]
				{
					directEventJFunc3.ToScript(),
					manager.WindowUnloadMsg
				}));
			}
			if (!manager.DirectEvents.WindowResize.IsDefault)
			{
				JFunction directEventJFunc4 = manager.GetDirectEventJFunc(manager.DirectEvents.WindowResize, "WindowResize");
				realManager.RegisterClientScriptBlock("{0}_WindowResize".FormatWith(manager.ClientID), "Ext.on(\"resize\", {0}, window);".FormatWith(directEventJFunc4.ToScript()));
			}
		}

		// Token: 0x060009FE RID: 2558 RVA: 0x00017BF8 File Offset: 0x00015DF8
		internal void RegisterCustomListeners()
		{
			if (RequestManager.IsAjaxRequest)
			{
				return;
			}
			foreach (Listener listener in this.CustomListeners)
			{
				if (!listener.IsDefault)
				{
					string text = new ClientConfig().Serialize(listener);
					if (listener.Target.IsEmpty())
					{
						throw new InvalidOperationException("The target should be define in custom listener event");
					}
					string text2 = TokenUtils.ParseAndNormalize(listener.Target, this);
					this.RegisterOnReadyScript("Ext.net.on({0},\"{1}\",{2}, this, \"client\");".FormatWith(new object[]
					{
						text2,
						listener.EventName.IsEmpty() ? "click" : listener.EventName.ToLowerInvariant(),
						text
					}));
				}
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <returns></returns>
		// Token: 0x060009FF RID: 2559 RVA: 0x00017CC8 File Offset: 0x00015EC8
		[Description("")]
		public virtual string BuildAll()
		{
			return this.BuildLicensed(true, null);
		}

		/// <summary>
		///
		/// </summary>
		/// <returns></returns>
		// Token: 0x06000A00 RID: 2560 RVA: 0x00017CE8 File Offset: 0x00015EE8
		[Description("")]
		public virtual string BuildStyleBlock()
		{
			if (this.ClientStyleBlockBag.Count == 0)
			{
				return "";
			}
			StringBuilder stringBuilder = new StringBuilder(256);
			bool flag = true;
			foreach (KeyValuePair<string, string> keyValuePair in this.ClientStyleBlockBag)
			{
				if (flag)
				{
					stringBuilder.Append("        " + keyValuePair.Value);
					flag = false;
				}
				else
				{
					stringBuilder.Append(string.Format("\n        {0}", keyValuePair.Value));
				}
			}
			return string.Format("\n    <style type=\"text/css\">\n{0}\n    </style>", stringBuilder.ToString());
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000204 RID: 516
		// (get) Token: 0x06000A01 RID: 2561 RVA: 0x00017D9C File Offset: 0x00015F9C
		[Description("")]
		public virtual CultureInfo CurrentLocale
		{
			get
			{
				string text = this.Locale;
				this.currentLocale = CultureInfo.InvariantCulture;
				if (!text.Equals("ignore", StringComparison.InvariantCultureIgnoreCase))
				{
					if (text.Equals("client", StringComparison.InvariantCultureIgnoreCase) && HttpContext.Current != null && HttpContext.Current.Request.UserLanguages != null && HttpContext.Current.Request.UserLanguages.Length != 0)
					{
						text = HttpContext.Current.Request.UserLanguages[0];
					}
					try
					{
						this.currentLocale = new CultureInfo(text);
					}
					catch (Exception)
					{
					}
				}
				return this.currentLocale;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <returns></returns>
		// Token: 0x06000A02 RID: 2562 RVA: 0x00017E3C File Offset: 0x0001603C
		[Description("")]
		public virtual string BuildDirectMethodProxies()
		{
			return this.BuildDirectMethodProxies(false);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="dynamicOnly"></param>
		/// <returns></returns>
		// Token: 0x06000A03 RID: 2563 RVA: 0x00017E48 File Offset: 0x00016048
		[Description("")]
		public virtual string BuildDirectMethodProxies(bool dynamicOnly)
		{
			if (this.DirectMethodProxy == ClientProxy.Ignore)
			{
				return "";
			}
			Dictionary<string, Dictionary<string, ResourceManager.DirectMethodList>> dictionary = this.GroupDirectMethodsByNamespace(dynamicOnly);
			StringBuilder stringBuilder = new StringBuilder(256);
			foreach (KeyValuePair<string, Dictionary<string, ResourceManager.DirectMethodList>> keyValuePair in dictionary)
			{
				string key = keyValuePair.Key;
				stringBuilder.AppendFormat("Ext.ns(\"{0}\");", key);
				Dictionary<string, ResourceManager.DirectMethodList> value = keyValuePair.Value;
				stringBuilder.Append("Ext.apply(".ConcatWith(new object[]
				{
					key,
					", { "
				}));
				foreach (KeyValuePair<string, ResourceManager.DirectMethodList> keyValuePair2 in value)
				{
					string key2 = keyValuePair2.Key;
					ResourceManager.DirectMethodList value2 = keyValuePair2.Value;
					if (key2.IsNotEmpty())
					{
						stringBuilder.Append(key2);
						stringBuilder.Append(":{");
					}
					bool flag = false;
					foreach (DirectMethod directMethod in value2)
					{
						if (flag)
						{
							stringBuilder.Append(",");
						}
						directMethod.GenerateProxy(stringBuilder, directMethod.ControlID, this.Page.Request.Url.LocalPath);
						flag = true;
					}
					if (key2.IsNotEmpty())
					{
						stringBuilder.Append("}");
					}
					stringBuilder.Append(",");
				}
				if (stringBuilder[stringBuilder.Length - 1] == ',')
				{
					stringBuilder.Remove(stringBuilder.Length - 1, 1);
				}
				stringBuilder.Append(" });");
			}
			return stringBuilder.ToString();
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="control"></param>
		// Token: 0x06000A04 RID: 2564 RVA: 0x00018058 File Offset: 0x00016258
		[Description("")]
		public void AddDirectMethodControl(Control control)
		{
			this.AddDirectMethodControl(control, false);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="control"></param>
		/// <param name="isDynamic"></param>
		// Token: 0x06000A05 RID: 2565 RVA: 0x00018064 File Offset: 0x00016264
		[Description("")]
		public void AddDirectMethodControl(Control control, bool isDynamic)
		{
			BaseControl baseControl = control as BaseControl;
			if (isDynamic || (baseControl != null && baseControl.IsDynamic))
			{
				if (!this.dynamicDirectMethodControls.Contains(control))
				{
					this.dynamicDirectMethodControls.Add(control);
					return;
				}
			}
			else if (!this.directMethodControls.Contains(control))
			{
				this.directMethodControls.Add(control);
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="control"></param>
		// Token: 0x06000A06 RID: 2566 RVA: 0x000180BB File Offset: 0x000162BB
		[Description("")]
		public void RemoveDirectMethodControl(Control control)
		{
			this.RemoveDirectMethodControl(control, false);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="control"></param>
		/// <param name="isDynamic"></param>
		// Token: 0x06000A07 RID: 2567 RVA: 0x000180C8 File Offset: 0x000162C8
		[Description("")]
		public void RemoveDirectMethodControl(Control control, bool isDynamic)
		{
			BaseControl baseControl = control as BaseControl;
			if (isDynamic || (baseControl != null && baseControl.IsDynamic))
			{
				if (this.dynamicDirectMethodControls.Contains(control))
				{
					this.dynamicDirectMethodControls.Remove(control);
					return;
				}
			}
			else if (this.directMethodControls.Contains(control))
			{
				this.directMethodControls.Remove(control);
			}
		}

		// Token: 0x06000A08 RID: 2568 RVA: 0x00018124 File Offset: 0x00016324
		private Dictionary<string, Dictionary<string, ResourceManager.DirectMethodList>> GroupDirectMethodsByNamespace(bool dynamicOnly)
		{
			Dictionary<string, Dictionary<string, ResourceManager.DirectMethodList>> dictionary = new Dictionary<string, Dictionary<string, ResourceManager.DirectMethodList>>();
			HttpContext context = HttpContext.Current;
			HandlerMethods handlerMethodsByType = HandlerMethods.GetHandlerMethodsByType(context, this.Page.GetType(), this.Page.TemplateSourceDirectory, false);
			List<UserControl> list = new List<UserControl>(0);
			if (!dynamicOnly)
			{
				ResourceManager.GroupDirectMethodsControl(dictionary, handlerMethodsByType, this.Page);
				list = ControlUtils.FindControls<UserControl>(this.Page);
			}
			if (!dynamicOnly || list.Count > 0)
			{
				foreach (UserControl userControl in list)
				{
					handlerMethodsByType = HandlerMethods.GetHandlerMethodsByType(context, userControl.GetType(), userControl.TemplateSourceDirectory, false);
					ResourceManager.GroupDirectMethodsControl(dictionary, handlerMethodsByType, userControl);
				}
			}
			if (!dynamicOnly || this.directMethodControls.Count > 0)
			{
				foreach (Control control in this.directMethodControls)
				{
					handlerMethodsByType = HandlerMethods.GetHandlerMethodsByType(context, control.GetType(), control.TemplateSourceDirectory, false);
					ResourceManager.GroupDirectMethodsControl(dictionary, handlerMethodsByType, control);
				}
			}
			if (dynamicOnly || this.dynamicDirectMethodControls.Count > 0)
			{
				foreach (Control control2 in this.dynamicDirectMethodControls)
				{
					handlerMethodsByType = HandlerMethods.GetHandlerMethodsByType(context, control2.GetType(), control2.TemplateSourceDirectory, false);
					ResourceManager.GroupDirectMethodsControl(dictionary, handlerMethodsByType, control2);
				}
			}
			return dictionary;
		}

		// Token: 0x06000A09 RID: 2569 RVA: 0x000182C0 File Offset: 0x000164C0
		private static void GroupDirectMethodsControl(Dictionary<string, Dictionary<string, ResourceManager.DirectMethodList>> methods, HandlerMethods handler, Control control)
		{
			foreach (DirectMethod method in handler.StaticMethods)
			{
				ResourceManager.AddMethodToGroup(method, methods, control);
			}
			foreach (DirectMethod method2 in handler.InstanceMethods)
			{
				ResourceManager.AddMethodToGroup(method2, methods, control);
			}
		}

		// Token: 0x06000A0A RID: 2570 RVA: 0x00018318 File Offset: 0x00016518
		private static void AddMethodToGroup(DirectMethod method, Dictionary<string, Dictionary<string, ResourceManager.DirectMethodList>> methods, Control control)
		{
			if (method.Attribute.ClientProxy == ClientProxy.Ignore)
			{
				return;
			}
			string @namespace = method.Attribute.Namespace;
			if (!methods.ContainsKey(@namespace))
			{
				methods[@namespace] = new Dictionary<string, ResourceManager.DirectMethodList>();
			}
			string key = ResourceManager.GetControlIdentification(control, method.Attribute) ?? "";
			if (!methods[@namespace].ContainsKey(key))
			{
				methods[@namespace][key] = new ResourceManager.DirectMethodList();
			}
			method = method.Clone();
			method.ControlID = ((control is Page) ? null : ((control is BaseControl) ? ((BaseControl)control).ConfigID : control.ClientID));
			methods[@namespace][key].Add(method);
		}

		// Token: 0x06000A0B RID: 2571 RVA: 0x000183D4 File Offset: 0x000165D4
		internal static string GetControlIdentification(Control control, DirectMethodAttribute dmAttr)
		{
			DirectMethodProxyIDMode directMethodProxyIDMode = (dmAttr != null) ? dmAttr.IDMode : DirectMethodProxyIDMode.Default;
			string text = (dmAttr != null) ? dmAttr.IDAlias : "";
			if (directMethodProxyIDMode == DirectMethodProxyIDMode.Default)
			{
				object[] customAttributes = control.GetType().GetCustomAttributes(typeof(DirectMethodProxyIDAttribute), true);
				DirectMethodProxyIDAttribute directMethodProxyIDAttribute = null;
				if (customAttributes.Length == 1)
				{
					directMethodProxyIDAttribute = (DirectMethodProxyIDAttribute)customAttributes[0];
				}
				if (directMethodProxyIDAttribute == null)
				{
					if (control is Page)
					{
						return null;
					}
					if (!(control is BaseControl))
					{
						return control.ClientID;
					}
					return ((BaseControl)control).ConfigID;
				}
				else
				{
					directMethodProxyIDMode = directMethodProxyIDAttribute.IDMode;
					text = directMethodProxyIDAttribute.Alias;
				}
			}
			else if (directMethodProxyIDMode == DirectMethodProxyIDMode.ClientID && control is Page)
			{
				return null;
			}
			if (text.IsNotEmpty() && (directMethodProxyIDMode == DirectMethodProxyIDMode.Default || directMethodProxyIDMode == DirectMethodProxyIDMode.ClientID))
			{
				directMethodProxyIDMode = DirectMethodProxyIDMode.Alias;
			}
			switch (directMethodProxyIDMode)
			{
			case DirectMethodProxyIDMode.None:
				return null;
			case DirectMethodProxyIDMode.ClientID:
				if (!(control is BaseControl))
				{
					return control.ClientID;
				}
				return ((BaseControl)control).ConfigID;
			case DirectMethodProxyIDMode.ID:
				return control.ID;
			case DirectMethodProxyIDMode.Alias:
				return text;
			case DirectMethodProxyIDMode.AliasPlusID:
				return text + control.ID;
			default:
				throw new ArgumentOutOfRangeException();
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <returns></returns>
		// Token: 0x06000A0C RID: 2572 RVA: 0x000184D7 File Offset: 0x000166D7
		[Description("")]
		public virtual string BuildScriptBlock()
		{
			return this.BuildScriptBlock(true);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="withFunctionTemplate"></param>
		/// <returns></returns>
		// Token: 0x06000A0D RID: 2573 RVA: 0x000184E0 File Offset: 0x000166E0
		[Description("")]
		public virtual string BuildScriptBlock(bool withFunctionTemplate)
		{
			if (base.DesignMode)
			{
				return "";
			}
			StringBuilder stringBuilder = new StringBuilder(256);
			StringBuilder onready = new StringBuilder(256);
			bool isMicrosoftAjaxRequest = RequestManager.IsMicrosoftAjaxRequest;
			if (!RequestManager.IsAjaxRequest)
			{
				this.RegisterEvents(this);
				if (!this.ShowWarningOnAjaxFailure)
				{
					onready.Append("Ext.net.DirectEvent.showFailure = Ext.emptyFn;");
				}
				onready.Append(this.BuildDirectMethodProxies());
				if (this.ScriptBeforeClientInitBag.Count > 0)
				{
					foreach (string value in this.ScriptBeforeClientInitBag)
					{
						onready.Append(value);
					}
				}
				if (this.ScriptClientSpecialInitBag.Count > 0)
				{
					foreach (KeyValuePair<string, string> keyValuePair in this.ScriptClientSpecialInitBag)
					{
						onready.Append(this.Combine(keyValuePair.Key));
					}
				}
				if (this.ScriptClientInitBag.Count > 0)
				{
					foreach (KeyValuePair<string, string> keyValuePair2 in this.ScriptClientInitBag)
					{
						onready.Append(this.Combine(keyValuePair2.Key));
					}
				}
				this.AddInitAchorTag(onready);
				if (this.ScriptAfterClientInitBag.Count <= 0)
				{
					goto IL_1ED;
				}
				using (List<string>.Enumerator enumerator4 = this.ScriptAfterClientInitBag.GetEnumerator())
				{
					while (enumerator4.MoveNext())
					{
						string value2 = enumerator4.Current;
						onready.Append(value2);
					}
					goto IL_1ED;
				}
			}
			if (this.ScriptBeforeClientInitBag.Count > 0)
			{
				this.ScriptBeforeClientInitBag.Each(delegate(string item)
				{
					onready.Append(item);
				});
			}
			IL_1ED:
			this.RegisterDirectEvents();
			this.RegisterCustomListeners();
			foreach (KeyValuePair<long, string> keyValuePair3 in this.ScriptOnReadyBag)
			{
				onready.Append(keyValuePair3.Value);
			}
			bool flag = this.RenderStyles == ResourceLocationType.CDN;
			if (this.registeredIcons.Count > 0 && (this.RenderStyles != ResourceLocationType.Embedded && !flag) && RequestManager.IsAjaxRequest)
			{
				onready.Insert(0, "Ext.net.ResourceMgr.registerIcon({0});".FormatWith(this.RegisteredIcons));
			}
			string instanceScript = ResourceManager.GetInstanceScript();
			if (instanceScript.IsNotEmpty())
			{
				onready.Append(instanceScript);
			}
			if (RequestManager.IsAjaxRequest && this.ScriptAfterClientInitBag.Count > 0)
			{
				foreach (string value3 in this.ScriptAfterClientInitBag)
				{
					onready.Append(value3);
				}
			}
			if (!RequestManager.IsAjaxRequest && !isMicrosoftAjaxRequest)
			{
				stringBuilder.AppendFormat("Ext.net.ResourceMgr.init({0});", new ClientConfig().Serialize(this));
				if (this.StateProvider == StateProvider.Cookie)
				{
					stringBuilder.Append("Ext.state.Manager.setProvider(new Ext.state.CookieProvider());");
				}
				else if (this.StateProvider == StateProvider.LocalStorage)
				{
					stringBuilder.Append("Ext.state.Manager.setProvider(new Ext.state.LocalStorageProvider());");
				}
			}
			string text = BaseControl.EncodeScriptTags(onready.ToString());
			if (RequestManager.IsAjaxRequest)
			{
				stringBuilder.Append(text);
			}
			else if (Ext.Net.App.GetInstance() != null)
			{
				stringBuilder.Append(Ext.Net.App.GetInstance().ApplicationTemplate(text));
			}
			else if (this.App != null)
			{
				string arg = this.Namespace + "." + this.App.InitFnName;
				stringBuilder.AppendFormat("{0}=function(){{{1}}};", arg, text);
				if (this.App.AutoInit)
				{
					stringBuilder.AppendFormat("Ext.onReady({0});", arg);
				}
			}
			else
			{
				stringBuilder.AppendFormat(ResourceManager.OnReadyTemplate, text);
			}
			foreach (KeyValuePair<string, string> keyValuePair4 in this.ClientScriptBlockBag)
			{
				stringBuilder.Append(keyValuePair4.Value);
			}
			if (!withFunctionTemplate)
			{
				return stringBuilder.ToString();
			}
			return string.Format(isMicrosoftAjaxRequest ? "\n    <script type=\"text/javascript\">{0}</script>" : "    <script type=\"text/javascript\">\n    //<![CDATA[\n        {0}\n    //]]>\n    </script>\n", stringBuilder.ToString());
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="onready"></param>
		// Token: 0x06000A0E RID: 2574 RVA: 0x0001898C File Offset: 0x00016B8C
		protected virtual void AddInitAchorTag(StringBuilder onready)
		{
			if (!RequestManager.IsMicrosoftAjaxRequest)
			{
				onready.Append(Net.CreateToken(typeof(AnchorTag), new Dictionary<string, string>
				{
					{
						"id",
						"init_script"
					}
				}));
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000205 RID: 517
		// (get) Token: 0x06000A0F RID: 2575 RVA: 0x000189C0 File Offset: 0x00016BC0
		[ConfigOption("theme")]
		[DefaultValue("classic")]
		protected virtual string ThemeProxy
		{
			get
			{
				if (this.Theme == Theme.Classic)
				{
					return "classic";
				}
				if (this.Theme == Theme.None)
				{
					return "";
				}
				return this.Theme.ToString().ToLowerInvariant();
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000206 RID: 518
		// (get) Token: 0x06000A10 RID: 2576 RVA: 0x00018A05 File Offset: 0x00016C05
		[ConfigOption("id")]
		[Description("")]
		public override string UniqueID
		{
			get
			{
				if (!base.IsSelfRender)
				{
					return base.UniqueID;
				}
				return "";
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000207 RID: 519
		// (get) Token: 0x06000A11 RID: 2577 RVA: 0x00018A1B File Offset: 0x00016C1B
		[ConfigOption(JsonMode.Ignore)]
		[Description("")]
		protected override string ConfigIDProxy
		{
			get
			{
				return base.ConfigIDProxy;
			}
		}

		// Token: 0x06000A12 RID: 2578 RVA: 0x00018A24 File Offset: 0x00016C24
		internal void RegisterEvents(ResourceManager manager)
		{
			if (!manager.Listeners.DocumentReady.IsDefault)
			{
				string text = manager.Listeners.DocumentReady.FnInternal;
				if (manager.Listeners.DocumentReady.Delay > 0)
				{
					text = string.Format("Ext.defer({0}, {1});", text, manager.Listeners.DocumentReady.Delay);
				}
				else
				{
					text = string.Format("({0}).call(this);", text);
				}
				this.RegisterOnReadyScript(TokenUtils.ReplaceIDTokens(text, this.Page));
			}
			if (!manager.Listeners.WindowScroll.IsDefault)
			{
				string text2 = manager.Listeners.WindowScroll.FnInternal;
				string text3 = manager.Listeners.WindowScroll.Scope.IsNotEmpty() ? manager.Listeners.WindowScroll.Scope : "window";
				manager.Listeners.WindowScroll.Handler = "";
				manager.Listeners.WindowScroll.Fn = "";
				string text4 = new ClientConfig().Serialize(manager.Listeners.WindowScroll);
				text4 = (text4.IsEmpty() ? "{}" : text4);
				if (text2.IsEmpty())
				{
					text2 = "Ext.emptyFn";
				}
				this.RegisterClientScriptBlock(manager.ClientID.ConcatWith("_WindowScroll"), "Ext.getDoc().on(\"scroll\",{0},{1},{2});".FormatWith(new object[]
				{
					text2,
					text3,
					text4
				}));
			}
			if (!manager.Listeners.WindowUnload.IsDefault)
			{
				string text2 = manager.Listeners.WindowUnload.FnInternal;
				string text3 = manager.Listeners.WindowUnload.Scope.IsNotEmpty() ? manager.Listeners.WindowUnload.Scope : "window";
				manager.Listeners.WindowUnload.Handler = "";
				manager.Listeners.WindowUnload.Fn = "";
				string text4 = new ClientConfig().Serialize(manager.Listeners.WindowUnload);
				text4 = (text4.IsEmpty() ? "{}" : text4);
				if (text2.IsEmpty())
				{
					text2 = "Ext.emptyFn";
				}
				this.RegisterBeforeClientInitScript("Ext.getWin().on(\"beforeunload\",function(e){{if ({0}(e)){{e.browserEvent.returnValue=\"{1}\";}}}},{2}, {3});".FormatWith(new object[]
				{
					text2,
					manager.WindowUnloadMsg,
					text3,
					text4
				}));
			}
			if (!manager.Listeners.WindowResize.IsDefault)
			{
				string text2 = manager.Listeners.WindowResize.FnInternal;
				string text3 = manager.Listeners.WindowResize.Scope.IsNotEmpty() ? manager.Listeners.WindowResize.Scope : "window";
				manager.Listeners.WindowResize.Handler = "";
				manager.Listeners.WindowResize.Fn = "";
				string text4 = new ClientConfig().Serialize(manager.Listeners.WindowResize);
				text4 = (text4.IsEmpty() ? "{}" : text4);
				if (text2.IsEmpty())
				{
					text2 = "Ext.emptyFn";
				}
				this.RegisterClientScriptBlock(manager.ClientID.ConcatWith("_WindowResize"), "Ext.on(\"resize\", {0}, {1}, {2});".FormatWith(new object[]
				{
					text2,
					text3,
					text4
				}));
			}
			if (!manager.Listeners.BeforeAjaxRequest.IsDefault || !manager.Listeners.AjaxRequestComplete.IsDefault || !manager.Listeners.AjaxRequestException.IsDefault)
			{
				StringBuilder stringBuilder = new StringBuilder();
				stringBuilder.Append("{");
				if (!manager.Listeners.BeforeAjaxRequest.IsDefault)
				{
					manager.Listeners.BeforeAjaxRequest.SetArgumentList(manager.Listeners.GetType().GetProperty("BeforeAjaxRequest"));
					stringBuilder.Append("beforeajaxrequest:").Append(new ClientConfig().Serialize(manager.Listeners.BeforeAjaxRequest)).Append(",");
				}
				if (!manager.Listeners.AjaxRequestComplete.IsDefault)
				{
					manager.Listeners.AjaxRequestComplete.SetArgumentList(manager.Listeners.GetType().GetProperty("AjaxRequestComplete"));
					stringBuilder.Append("ajaxrequestcomplete:").Append(new ClientConfig().Serialize(manager.Listeners.AjaxRequestComplete)).Append(",");
				}
				if (!manager.Listeners.AjaxRequestException.IsDefault)
				{
					manager.Listeners.AjaxRequestException.SetArgumentList(manager.Listeners.GetType().GetProperty("AjaxRequestException"));
					stringBuilder.Append("ajaxrequestexception:").Append(new ClientConfig().Serialize(manager.Listeners.AjaxRequestException));
				}
				if (stringBuilder[stringBuilder.Length - 1] == ',')
				{
					stringBuilder.Remove(stringBuilder.Length - 1, 1);
				}
				stringBuilder.Append("}");
				this.RegisterBeforeClientInitScript("Ext.net.DirectEvent.on(".ConcatWith(new object[]
				{
					stringBuilder.ToString(),
					");"
				}));
			}
			this.RegisterScriptManagerDirectEvents(manager, this);
		}

		// Token: 0x06000A13 RID: 2579 RVA: 0x00018F34 File Offset: 0x00017134
		internal void RegisterInitID(BaseControl control)
		{
			IDMode idmode = control.IDMode;
			if (!control.IsIdRequired && (idmode == IDMode.Ignore || ((idmode == IDMode.Explicit || idmode == IDMode.Client || idmode == IDMode.Static) && control.IsGeneratedID)))
			{
				this.ExcludeFromLazyInit.Add(control.ClientID);
				return;
			}
			string clientID = control.ClientID;
			if (this.InitList.Contains(clientID))
			{
				string format = "A Control with an ID of \"{1}\" has already been initialized. Please ensure that all Controls have a unique id.\n\nThe following Control has the same ID as at least one other Control on the Page. All Controls must have a unique ID.\n\n*************************\nControl Details\n*************************\n\nID: {0}.\nClientID: {1}\nType: {2}\n\n*************************\nParent Control Details\n*************************\n\nID: {3}\nClientID: {4}\nType: {5}";
				throw new ArgumentException(format.FormatWith(new object[]
				{
					control.ID,
					control.ClientID,
					control.GetType().Name,
					control.Parent.ID,
					control.Parent.ClientID,
					control.Parent.GetType().Name
				}));
			}
			this.InitList.Add(clientID);
			if (control.IsGeneratedID && idmode == IDMode.Ignore)
			{
				this.ExcludeFromLazyInit.Add(clientID);
			}
		}

		// Token: 0x17000208 RID: 520
		// (get) Token: 0x06000A14 RID: 2580 RVA: 0x0001901A File Offset: 0x0001721A
		private List<string> InitList
		{
			get
			{
				if (this.initList == null)
				{
					this.initList = new List<string>();
				}
				return this.initList;
			}
		}

		// Token: 0x17000209 RID: 521
		// (get) Token: 0x06000A15 RID: 2581 RVA: 0x00019035 File Offset: 0x00017235
		private List<string> ExcludeFromLazyInit
		{
			get
			{
				if (this.excludeFromLazyInit == null)
				{
					this.excludeFromLazyInit = new List<string>();
				}
				return this.excludeFromLazyInit;
			}
		}

		// Token: 0x1700020A RID: 522
		// (get) Token: 0x06000A16 RID: 2582 RVA: 0x00019050 File Offset: 0x00017250
		private List<string> LazyList
		{
			get
			{
				if (this.lazyList == null)
				{
					this.lazyList = new List<string>();
				}
				return this.lazyList;
			}
		}

		// Token: 0x06000A17 RID: 2583 RVA: 0x0001906B File Offset: 0x0001726B
		private bool GetIsExcluded(string key)
		{
			return this.LazyList.IndexOf(key) > -1;
		}

		// Token: 0x06000A18 RID: 2584 RVA: 0x0001907C File Offset: 0x0001727C
		private string Combine(string key)
		{
			string text = "";
			try
			{
				text = this.ScriptClientInitBag[key];
			}
			catch (KeyNotFoundException)
			{
				try
				{
					text = this.ScriptClientSpecialInitBag[key];
				}
				catch (KeyNotFoundException)
				{
					return "";
				}
			}
			if (text.IsNotEmpty())
			{
				MatchCollection matchCollection = ResourceManager.ClientInit_RE.Matches(text);
				if (this.GetIsExcluded(key))
				{
					return "";
				}
				if (matchCollection.Count == 0)
				{
					return text;
				}
				foreach (object obj in matchCollection)
				{
					Match match = (Match)obj;
					string text2 = match.Value.Chop();
					if (this.ScriptClientInitBag.ContainsKey(text2) || this.ScriptClientSpecialInitBag.ContainsKey(text2))
					{
						text = text.Replace(match.Value, this.Combine(text2));
						this.LazyList.Add(text2);
					}
				}
			}
			return text;
		}

		// Token: 0x06000A19 RID: 2585 RVA: 0x000191A0 File Offset: 0x000173A0
		private void AddScript(string key, string value)
		{
			if (value.IsEmpty())
			{
				return;
			}
			Control control = this.MicrosoftScriptManager;
			if (control != null && RequestManager.IsMicrosoftAjaxRequest)
			{
				Type type = control.GetType();
				if (control.GetType().FullName.Contains("ToolkitScriptManager"))
				{
					type = control.GetType().BaseType;
				}
				try
				{
					Type[] types = new Type[]
					{
						typeof(Control),
						typeof(Type),
						typeof(string),
						typeof(string),
						typeof(bool)
					};
					MethodInfo method = type.GetMethod("RegisterStartupScript", types);
					object[] parameters = new object[]
					{
						this.Page,
						this.Page.GetType(),
						key,
						value,
						false
					};
					method.Invoke(control, parameters);
					return;
				}
				catch
				{
					return;
				}
			}
			this.AddScriptItem(key, value, false);
		}

		// Token: 0x06000A1A RID: 2586 RVA: 0x000192A8 File Offset: 0x000174A8
		internal void AddScriptItem(string key, string value, bool addToStart)
		{
			this.AddItem(this.scriptBuilder, key, value, addToStart);
		}

		// Token: 0x06000A1B RID: 2587 RVA: 0x000192B9 File Offset: 0x000174B9
		internal void AddScriptFilesItem(string key, string value, bool addToStart)
		{
			this.AddItem(this.scriptFilesBuilder, key, value, addToStart);
		}

		// Token: 0x06000A1C RID: 2588 RVA: 0x000192CA File Offset: 0x000174CA
		internal void AddStyleItem(string key, string value, bool addToStart)
		{
			this.AddItem(this.styleBuilder, key, value, addToStart);
		}

		// Token: 0x06000A1D RID: 2589 RVA: 0x000192DB File Offset: 0x000174DB
		internal void AddItem(StringBuilder builder, string key, string value, bool addToStart)
		{
			if (!RequestManager.IsMicrosoftAjaxRequest)
			{
				if (builder != null)
				{
					if (addToStart)
					{
						builder.Insert(0, value);
						return;
					}
					builder.Append(value);
					return;
				}
				else
				{
					this.Page.ClientScript.RegisterStartupScript(base.GetType(), key, value, false);
				}
			}
		}

		// Token: 0x06000A1E RID: 2590 RVA: 0x00019318 File Offset: 0x00017518
		internal void DesignAddItem(string key, string value, bool addToStart)
		{
			LiteralControl literalControl = new LiteralControl(value);
			literalControl.ID = key;
			if (this.Page.Header == null)
			{
				this.Page.ClientScript.RegisterStartupScript(base.GetType(), key, value, false);
				return;
			}
			if (addToStart)
			{
				this.Page.Header.Controls.AddAt(0, literalControl);
				return;
			}
			this.Page.Header.Controls.Add(literalControl);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x1700020B RID: 523
		// (get) Token: 0x06000A1F RID: 2591 RVA: 0x0001938B File Offset: 0x0001758B
		[Description("")]
		public List<ResourcePlaceHolder> ResourceContainers
		{
			get
			{
				if (this.resourceContainers == null)
				{
					this.resourceContainers = (ControlUtils.FindControls<ResourcePlaceHolder>(this.Page, true) ?? new List<ResourcePlaceHolder>(0));
				}
				return this.resourceContainers;
			}
		}

		// Token: 0x06000A20 RID: 2592 RVA: 0x000193B8 File Offset: 0x000175B8
		private void ValidateContainers()
		{
			if (!this.validated)
			{
				foreach (ResourcePlaceHolder resourcePlaceHolder in this.ResourceContainers)
				{
					if (this.GetResourceContainerCount(resourcePlaceHolder.Mode) > 1)
					{
						throw new Exception("Several resource containers with the same type (" + resourcePlaceHolder.Mode.ToString() + ") is not allowed.");
					}
				}
				this.validated = true;
			}
		}

		// Token: 0x06000A21 RID: 2593 RVA: 0x0001944C File Offset: 0x0001764C
		private int GetResourceContainerCount(ResourceMode type)
		{
			int num = 0;
			foreach (ResourcePlaceHolder resourcePlaceHolder in this.ResourceContainers)
			{
				if (resourcePlaceHolder.Mode == type)
				{
					num++;
				}
			}
			return num;
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="type"></param>
		/// <returns></returns>
		// Token: 0x06000A22 RID: 2594 RVA: 0x000194A8 File Offset: 0x000176A8
		[Description("")]
		public ResourcePlaceHolder GetResourceContainerByType(ResourceMode type)
		{
			if (base.IsSelfRender)
			{
				string key = "";
				switch (type)
				{
				case ResourceMode.Style:
					key = "Ext.Net.InitStyle";
					break;
				case ResourceMode.Script:
					key = "Ext.Net.InitScript";
					break;
				case ResourceMode.ScriptFiles:
					key = "Ext.Net.InitScriptFiles";
					break;
				}
				return HttpContext.Current.Items[key] as ResourcePlaceHolder;
			}
			this.ValidateContainers();
			foreach (ResourcePlaceHolder resourcePlaceHolder in this.ResourceContainers)
			{
				if (resourcePlaceHolder.Mode == type)
				{
					return resourcePlaceHolder;
				}
			}
			return null;
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x1700020C RID: 524
		// (get) Token: 0x06000A23 RID: 2595 RVA: 0x00019558 File Offset: 0x00017758
		[Browsable(false)]
		[Description("")]
		public virtual ResourcePlaceHolder ResourcePlaceHolder
		{
			get
			{
				if (this.resourcePlaceHolder == null && !this.resourcePlaceHolderChecked)
				{
					this.resourcePlaceHolder = this.GetResourceContainerByType(ResourceMode.Script);
					this.resourcePlaceHolderChecked = true;
				}
				return this.resourcePlaceHolder;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x1700020D RID: 525
		// (get) Token: 0x06000A24 RID: 2596 RVA: 0x00019584 File Offset: 0x00017784
		[Browsable(false)]
		[Description("")]
		public virtual ResourcePlaceHolder ScriptFilesContainer
		{
			get
			{
				if (this.scriptFilesContainer == null && !this.scriptFilesContainerChecked)
				{
					this.scriptFilesContainer = this.GetResourceContainerByType(ResourceMode.ScriptFiles);
					this.scriptFilesContainerChecked = true;
				}
				return this.scriptFilesContainer;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x1700020E RID: 526
		// (get) Token: 0x06000A25 RID: 2597 RVA: 0x000195B0 File Offset: 0x000177B0
		[Browsable(false)]
		[Description("")]
		public virtual ResourcePlaceHolder StyleContainer
		{
			get
			{
				if (this.styleContainer == null && !this.styleContainerChecked)
				{
					this.styleContainer = this.GetResourceContainerByType(ResourceMode.Style);
					this.styleContainerChecked = true;
				}
				return this.styleContainer;
			}
		}

		// Token: 0x1700020F RID: 527
		// (get) Token: 0x06000A26 RID: 2598 RVA: 0x000195DC File Offset: 0x000177DC
		private Control MicrosoftScriptManager
		{
			get
			{
				if (this.microsoftScriptManager == null)
				{
					this.microsoftScriptManager = ControlUtils.FindControlByTypeName(this, "System.Web.UI.ScriptManager");
				}
				return this.microsoftScriptManager;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000210 RID: 528
		// (get) Token: 0x06000A27 RID: 2599 RVA: 0x00019600 File Offset: 0x00017800
		[Browsable(false)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Hidden)]
		[Description("")]
		[DefaultValue("")]
		public virtual string ApplicationName
		{
			get
			{
				if (HttpContext.Current == null)
				{
					return "";
				}
				string applicationPath = HttpContext.Current.Request.ApplicationPath;
				if (!base.DesignMode && applicationPath.IsNotEmpty())
				{
					return applicationPath.Substring(1, applicationPath.Length - 1);
				}
				return "";
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="resourceName"></param>
		/// <returns></returns>
		// Token: 0x06000A28 RID: 2600 RVA: 0x0001964F File Offset: 0x0001784F
		[Description("")]
		public virtual string GetWebResourceUrl(string resourceName)
		{
			return this.GetWebResourceUrl(base.GetType(), resourceName);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000211 RID: 529
		// (get) Token: 0x06000A29 RID: 2601 RVA: 0x00019660 File Offset: 0x00017860
		[Description("")]
		public static string CacheBuster
		{
			get
			{
				if (HttpContext.Current == null)
				{
					return "";
				}
				if (HttpContext.Current.Application["Ext.Net.CacheBuster"] != null)
				{
					return (string)HttpContext.Current.Application["Ext.Net.CacheBuster"];
				}
				string productVersion = FileVersionInfo.GetVersionInfo(Assembly.GetExecutingAssembly().Location).ProductVersion;
				HttpContext.Current.Application["Ext.Net.CacheBuster"] = productVersion;
				return productVersion;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="type"></param>
		/// <param name="resourceName"></param>
		/// <returns></returns>
		// Token: 0x06000A2A RID: 2602 RVA: 0x000196D8 File Offset: 0x000178D8
		[Description("")]
		public virtual string GetWebResourceUrl(Type type, string resourceName)
		{
			if (this.Page == null)
			{
				this.Page = new Page();
			}
			if (base.DesignMode || !this.CleanResourceUrl || !ResourceHandler.HasHandler())
			{
				return HttpUtility.HtmlAttributeEncode(this.Page.ClientScript.GetWebResourceUrl(type, resourceName));
			}
			bool flag = resourceName.EndsWith(".js") || resourceName.EndsWith(".css");
			string text;
			if (resourceName.StartsWith("Ext.Net.Build.Ext.Net"))
			{
				text = (flag ? "?v=".ConcatWith(ResourceManager.CacheBuster) : "");
				return this.ResolveUrlLink("~/{0}/ext.axd{1}".FormatWith(new object[]
				{
					resourceName.Replace("Ext.Net.Build.Ext.Net", "").Replace('.', '/').ReplaceLastInstanceOf("/", "-"),
					text
				}));
			}
			resourceName = resourceName.Replace('.', '/').ReplaceLastInstanceOf("/", "-");
			Assembly assembly = type.Assembly;
			string text2 = assembly.GetHashCode().ToString();
			if (ResourceHandler.AssembliesCache[text2] == null)
			{
				ResourceHandler.AssembliesCache[text2] = assembly.GetName();
				ResourceHandler.AssembliesCache["_t_" + text2] = type;
			}
			text = (flag ? "?v=".ConcatWith(assembly.GetName().Version.Revision.ToString()) : "");
			return this.ResolveUrlLink("~/{0}/ext.axd{1}{2}h={3}".FormatWith(new object[]
			{
				resourceName,
				text,
				(text.Length == 0) ? "?" : "&",
				text2
			}));
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="resourceName"></param>
		/// <returns></returns>
		// Token: 0x06000A2B RID: 2603 RVA: 0x00019886 File Offset: 0x00017A86
		[Description("")]
		public virtual string GetWebResourceAsString(string resourceName)
		{
			return this.GetWebResourceAsString(base.GetType(), resourceName);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="type"></param>
		/// <param name="resourceName"></param>
		/// <returns></returns>
		// Token: 0x06000A2C RID: 2604 RVA: 0x00019898 File Offset: 0x00017A98
		[Description("")]
		public virtual string GetWebResourceAsString(Type type, string resourceName)
		{
			string result = "";
			using (StreamReader streamReader = new StreamReader(type.Assembly.GetManifestResourceStream(null, resourceName)))
			{
				result = streamReader.ReadToEnd();
				streamReader.Close();
			}
			return result;
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="src"></param>
		/// <param name="type"></param>
		/// <returns></returns>
		// Token: 0x06000A2D RID: 2605 RVA: 0x000198E8 File Offset: 0x00017AE8
		[Description("")]
		public virtual string ParseCssWebResourceUrls(Type type, string src)
		{
			return ResourceManager.CssWebResourceUrls_RE.Replace(src, delegate(Match match)
			{
				string resourceName = match.Value.Replace("<%=WebResource(\"", "").Replace("\")%>", "");
				return this.GetWebResourceUrl(type, resourceName);
			});
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000212 RID: 530
		// (get) Token: 0x06000A2E RID: 2606 RVA: 0x00019920 File Offset: 0x00017B20
		[Description("")]
		[DefaultValue("")]
		protected string RegisteredIcons
		{
			get
			{
				if (this.registeredIcons.Count == 0)
				{
					return "";
				}
				StringBuilder stringBuilder = new StringBuilder();
				bool flag = this.CleanResourceUrl && ResourceHandler.HasHandler();
				stringBuilder.Append("[");
				for (int i = 0; i < this.registeredIcons.Count; i++)
				{
					if (flag)
					{
						stringBuilder.Append("\"").Append(this.registeredIcons[i].ToString()).Append("\"");
					}
					else
					{
						stringBuilder.AppendFormat("{{name:\"{0}\",url:\"{1}\"}}", this.registeredIcons[i].ToString(), this.GetIconUrl(this.registeredIcons[i]));
					}
					stringBuilder.Append(",");
				}
				stringBuilder.Remove(stringBuilder.Length - 1, 1);
				stringBuilder.Append("]");
				return stringBuilder.ToString();
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="icon"></param>
		// Token: 0x06000A2F RID: 2607 RVA: 0x00019A20 File Offset: 0x00017C20
		[Description("")]
		public virtual void RegisterIcon(Icon icon)
		{
			if (X.IsAjaxRequest)
			{
				X.ResourceManager.Call("registerIcon", new object[]
				{
					icon
				});
				return;
			}
			if (this.registeredIcons.Contains(icon) || icon == Icon.None)
			{
				return;
			}
			if (base.IsSelfRender)
			{
				List<Icon> globalIcons = ResourceManager.GlobalIcons;
				if (!globalIcons.Contains(icon))
				{
					globalIcons.Add(icon);
				}
			}
			this.registeredIcons.Add(icon);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="icon"></param>
		// Token: 0x06000A30 RID: 2608 RVA: 0x00019A90 File Offset: 0x00017C90
		[Description("")]
		public static void RegisterGlobalIcon(Icon icon)
		{
			if (icon == Icon.None)
			{
				return;
			}
			List<Icon> globalIcons = ResourceManager.GlobalIcons;
			if (!globalIcons.Contains(icon))
			{
				globalIcons.Add(icon);
			}
			ResourceManager instance = ResourceManager.GetInstance();
			if (instance != null)
			{
				if (instance.registeredIcons.Contains(icon))
				{
					return;
				}
				instance.registeredIcons.Add(icon);
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000A31 RID: 2609 RVA: 0x00019ADB File Offset: 0x00017CDB
		public static void RegisterGlobalScript(string url)
		{
			ResourceManager.RegisterGlobalResource(new ClientResourceItem(url));
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000A32 RID: 2610 RVA: 0x00019AE8 File Offset: 0x00017CE8
		public static void RegisterGlobalScript(Type type, string resourceName)
		{
			ResourceManager.RegisterGlobalResource(new ClientResourceItem(type, resourceName));
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000A33 RID: 2611 RVA: 0x00019AF6 File Offset: 0x00017CF6
		public static void RegisterGlobalStyle(string url)
		{
			ResourceManager.RegisterGlobalResource(new ClientResourceItem(url, true));
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000A34 RID: 2612 RVA: 0x00019B04 File Offset: 0x00017D04
		public static void RegisterGlobalStyle(Type type, string resourceName)
		{
			ResourceManager.RegisterGlobalResource(new ClientResourceItem(type, resourceName, true));
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="resource"></param>
		// Token: 0x06000A35 RID: 2613 RVA: 0x00019B14 File Offset: 0x00017D14
		public static void RegisterGlobalResource(ClientResourceItem resource)
		{
			List<ClientResourceItem> globalClientResources = ResourceManager.GlobalClientResources;
			if (!globalClientResources.Contains(resource))
			{
				globalClientResources.Add(resource);
			}
			ResourceManager instance = ResourceManager.GetInstance();
			if (instance != null)
			{
				if (!resource.IsCss)
				{
					if (resource.Path.IsNotEmpty())
					{
						instance.RegisterClientScriptInclude(resource.Path, resource.Path);
						return;
					}
					if (resource.PathEmbedded.IsNotEmpty())
					{
						instance.RegisterClientScriptInclude(resource.Type, resource.PathEmbedded);
						return;
					}
				}
				else
				{
					if (resource.Path.IsNotEmpty())
					{
						instance.RegisterClientStyleInclude(resource.Path, resource.Path);
						return;
					}
					if (resource.PathEmbedded.IsNotEmpty())
					{
						instance.RegisterClientStyleInclude(resource.Type, resource.PathEmbedded);
					}
				}
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="ns"></param>
		// Token: 0x06000A36 RID: 2614 RVA: 0x00019BCC File Offset: 0x00017DCC
		[Description("")]
		public virtual void RegisterNS(string ns)
		{
			if (this.registeredNS.Contains(ns))
			{
				return;
			}
			if (base.IsSelfRender)
			{
				List<string> globalNS = this.GlobalNS;
				if (!globalNS.Contains(ns))
				{
					globalNS.Add(ns);
				}
			}
			this.registeredNS.Add(ns);
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000213 RID: 531
		// (get) Token: 0x06000A37 RID: 2615 RVA: 0x00019C14 File Offset: 0x00017E14
		[Description("")]
		[DefaultValue("")]
		protected string RegisteredNS
		{
			get
			{
				if (this.registeredNS.Count == 0)
				{
					return "[]";
				}
				StringBuilder stringBuilder = new StringBuilder();
				stringBuilder.Append("[");
				for (int i = 0; i < this.registeredNS.Count; i++)
				{
					stringBuilder.Append(JSON.Serialize(this.registeredNS[i]));
					stringBuilder.Append(",");
				}
				stringBuilder.Remove(stringBuilder.Length - 1, 1);
				stringBuilder.Append("]");
				return stringBuilder.ToString();
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000214 RID: 532
		// (get) Token: 0x06000A38 RID: 2616 RVA: 0x00019CA4 File Offset: 0x00017EA4
		internal static List<Icon> GlobalIcons
		{
			get
			{
				if (HttpContext.Current == null)
				{
					return new List<Icon>();
				}
				if (HttpContext.Current.Items["Ext.Net.GlobalIcons"] == null)
				{
					List<Icon> value = new List<Icon>();
					HttpContext.Current.Items["Ext.Net.GlobalIcons"] = value;
				}
				return (List<Icon>)HttpContext.Current.Items["Ext.Net.GlobalIcons"];
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000215 RID: 533
		// (get) Token: 0x06000A39 RID: 2617 RVA: 0x00019D08 File Offset: 0x00017F08
		internal static List<ClientResourceItem> GlobalClientResources
		{
			get
			{
				if (HttpContext.Current == null)
				{
					return new List<ClientResourceItem>();
				}
				if (HttpContext.Current.Items["Ext.Net.GlobalClientResources"] == null)
				{
					List<ClientResourceItem> value = new List<ClientResourceItem>();
					HttpContext.Current.Items["Ext.Net.GlobalClientResources"] = value;
				}
				return (List<ClientResourceItem>)HttpContext.Current.Items["Ext.Net.GlobalClientResources"];
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000216 RID: 534
		// (get) Token: 0x06000A3A RID: 2618 RVA: 0x00019D6C File Offset: 0x00017F6C
		protected virtual List<string> GlobalNS
		{
			get
			{
				if (HttpContext.Current == null)
				{
					return new List<string>();
				}
				if (HttpContext.Current.Items["Ext.Net.GlobalNS"] == null)
				{
					List<string> value = new List<string>();
					HttpContext.Current.Items["Ext.Net.GlobalNS"] = value;
				}
				return (List<string>)HttpContext.Current.Items["Ext.Net.GlobalNS"];
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="icon"></param>
		/// <returns></returns>
		// Token: 0x06000A3B RID: 2619 RVA: 0x00019DD0 File Offset: 0x00017FD0
		[Description("")]
		public static string GetIconClassName(Icon icon)
		{
			if (icon == Icon.None)
			{
				return "";
			}
			return "icon-{0}".FormatWith(icon.ToString().ToLowerInvariant());
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="icon"></param>
		/// <returns></returns>
		// Token: 0x06000A3C RID: 2620 RVA: 0x00019DF7 File Offset: 0x00017FF7
		[Description("")]
		public static string GetIconRequester(Icon icon)
		{
			if (icon == Icon.None)
			{
				return "";
			}
			return TokenUtils.Settings.RawMarker + "X.net.RM.getIcon(\"{0}\")".FormatWith(icon.ToString());
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="icon"></param>
		/// <returns></returns>
		// Token: 0x06000A3D RID: 2621 RVA: 0x00019E28 File Offset: 0x00018028
		[Description("")]
		public virtual string GetIconClass(Icon icon)
		{
			if (icon != Icon.None)
			{
				return ".{0}{{background-image:url({1}) !important;}}".FormatWith(new object[]
				{
					ResourceManager.GetIconClassName(icon),
					this.GetIconUrl(icon)
				});
			}
			return "";
		}

		/// <summary>
		/// An Observable through which Ext fires global events.
		/// </summary>
		// Token: 0x17000217 RID: 535
		// (get) Token: 0x06000A3E RID: 2622 RVA: 0x00019E56 File Offset: 0x00018056
		// (set) Token: 0x06000A3F RID: 2623 RVA: 0x00019E71 File Offset: 0x00018071
		[ConfigOption("globalEvents", JsonMode.Object)]
		[NotifyParentProperty(true)]
		[PersistenceMode(PersistenceMode.InnerProperty)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Visible)]
		public virtual GlobalListeners GlobalEvents
		{
			get
			{
				if (this.globalEvents == null)
				{
					this.globalEvents = new GlobalListeners();
				}
				return this.globalEvents;
			}
			internal set
			{
				this.globalEvents = value;
			}
		}

		/// <summary>
		/// Client-side JavaScript Event Handlers
		/// </summary>
		// Token: 0x17000218 RID: 536
		// (get) Token: 0x06000A40 RID: 2624 RVA: 0x00019E7A File Offset: 0x0001807A
		// (set) Token: 0x06000A41 RID: 2625 RVA: 0x00019E95 File Offset: 0x00018095
		[Category("2. Observable")]
		[NotifyParentProperty(true)]
		[PersistenceMode(PersistenceMode.InnerProperty)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Visible)]
		[Description("Client-side JavaScript Event Handlers")]
		public virtual ResourceManagerListeners Listeners
		{
			get
			{
				if (this.listeners == null)
				{
					this.listeners = new ResourceManagerListeners();
				}
				return this.listeners;
			}
			internal set
			{
				this.listeners = value;
			}
		}

		/// <summary>
		/// Custom Client-side JavaScript Event Handlers
		/// </summary>
		// Token: 0x17000219 RID: 537
		// (get) Token: 0x06000A42 RID: 2626 RVA: 0x00019E9E File Offset: 0x0001809E
		// (set) Token: 0x06000A43 RID: 2627 RVA: 0x00019EB9 File Offset: 0x000180B9
		[Category("2. Observable")]
		[NotifyParentProperty(true)]
		[PersistenceMode(PersistenceMode.InnerProperty)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Visible)]
		[Description("Custom Client-side JavaScript Event Handlers")]
		public virtual ListenerCollection CustomListeners
		{
			get
			{
				if (this.customListeners == null)
				{
					this.customListeners = new ListenerCollection();
				}
				return this.customListeners;
			}
			internal set
			{
				this.customListeners = value;
			}
		}

		/// <summary>
		/// Server-side Ajax Event Handlers
		/// </summary>
		// Token: 0x1700021A RID: 538
		// (get) Token: 0x06000A44 RID: 2628 RVA: 0x00019EC2 File Offset: 0x000180C2
		// (set) Token: 0x06000A45 RID: 2629 RVA: 0x00019EDD File Offset: 0x000180DD
		[Category("2. Observable")]
		[NotifyParentProperty(true)]
		[PersistenceMode(PersistenceMode.InnerProperty)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Visible)]
		[Description("Server-side Ajax Event Handlers")]
		public ResourceManagerDirectEvents DirectEvents
		{
			get
			{
				if (this.directEvents == null)
				{
					this.directEvents = new ResourceManagerDirectEvents();
				}
				return this.directEvents;
			}
			internal set
			{
				this.directEvents = value;
			}
		}

		/// <summary>
		/// Custom Server-side Ajax Event Handlers
		/// </summary>
		// Token: 0x1700021B RID: 539
		// (get) Token: 0x06000A46 RID: 2630 RVA: 0x00019EE6 File Offset: 0x000180E6
		// (set) Token: 0x06000A47 RID: 2631 RVA: 0x00019F14 File Offset: 0x00018114
		[Category("2. Observable")]
		[NotifyParentProperty(true)]
		[PersistenceMode(PersistenceMode.InnerProperty)]
		[DesignerSerializationVisibility(DesignerSerializationVisibility.Visible)]
		[Description("Custom Server-side Ajax Event Handlers")]
		public virtual DirectEventCollection CustomDirectEvents
		{
			get
			{
				if (this.customDirectEvents == null)
				{
					this.customDirectEvents = new DirectEventCollection();
					if (base.IsTrackingViewState)
					{
						((IStateManager)this.customDirectEvents).TrackViewState();
					}
				}
				return this.customDirectEvents;
			}
			internal set
			{
				this.customDirectEvents = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x1700021C RID: 540
		// (get) Token: 0x06000A48 RID: 2632 RVA: 0x00019F1D File Offset: 0x0001811D
		// (set) Token: 0x06000A49 RID: 2633 RVA: 0x00019F25 File Offset: 0x00018125
		[NotifyParentProperty(true)]
		[PersistenceMode(PersistenceMode.InnerProperty)]
		[Description("")]
		public virtual StartupMask StartupMask
		{
			get
			{
				return this.startupMask;
			}
			set
			{
				this.startupMask = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x1700021D RID: 541
		// (get) Token: 0x06000A4A RID: 2634 RVA: 0x00019F2E File Offset: 0x0001812E
		// (set) Token: 0x06000A4B RID: 2635 RVA: 0x00019F36 File Offset: 0x00018136
		[NotifyParentProperty(true)]
		[PersistenceMode(PersistenceMode.InnerProperty)]
		[Description("")]
		public virtual AppInit App
		{
			get
			{
				return this.app;
			}
			set
			{
				this.app = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <returns></returns>
		// Token: 0x06000A4C RID: 2636 RVA: 0x00019F3F File Offset: 0x0001813F
		[Description("")]
		public static ResourceManager GetInstance()
		{
			return ResourceManager.GetInstance(HttpContext.Current);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="page"></param>
		/// <exception cref="T:System.ArgumentNullException"></exception>
		/// <returns></returns>
		// Token: 0x06000A4D RID: 2637 RVA: 0x00019F4B File Offset: 0x0001814B
		[Description("")]
		public static ResourceManager GetInstance(Page page)
		{
			if (page == null)
			{
				throw new ArgumentNullException("page");
			}
			return page.Items[typeof(ResourceManager)] as ResourceManager;
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="context"></param>
		/// <exception cref="T:System.ArgumentNullException"></exception>
		/// <returns></returns>
		// Token: 0x06000A4E RID: 2638 RVA: 0x00019F78 File Offset: 0x00018178
		[Description("")]
		public static ResourceManager GetInstance(HttpContext context)
		{
			if (context == null)
			{
				return null;
			}
			if (context.CurrentHandler is Page)
			{
				ResourceManager resourceManager = ((Page)HttpContext.Current.CurrentHandler).Items[typeof(ResourceManager)] as ResourceManager;
				if (resourceManager != null)
				{
					return resourceManager;
				}
			}
			return context.Items[typeof(ResourceManager)] as ResourceManager;
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="e"></param>
		// Token: 0x06000A4F RID: 2639 RVA: 0x00019FDF File Offset: 0x000181DF
		[Description("")]
		protected override void OnLoad(EventArgs e)
		{
			base.OnLoad(e);
			if (RequestManager.IsAjaxRequest && !this.Page.IsPostBack && !base.IsDynamic)
			{
				this.Page.LoadComplete += this.Page_AjaxLoadComplete;
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="sender"></param>
		/// <param name="e"></param>
		// Token: 0x06000A50 RID: 2640 RVA: 0x0001A01C File Offset: 0x0001821C
		[Description("")]
		protected void Page_AjaxLoadComplete(object sender, EventArgs e)
		{
			if (this.postbackPerformed)
			{
				return;
			}
			if (this.Page == null)
			{
				return;
			}
			string text = this.Page.Request["__EVENTARGUMENT"];
			if (text.IsNotEmpty())
			{
				string a = this.Page.Request["__EVENTTARGET"];
				if (a == this.UniqueID)
				{
					this.RaisePostBackEvent(text);
				}
				return;
			}
			if (base.DirectConfig == null)
			{
				return;
			}
			JToken jtoken = base.DirectConfig.SelectToken("config.__EVENTARGUMENT", false);
			if (jtoken == null)
			{
				throw new InvalidOperationException("Incorrect submit config - the '__EVENTARGUMENT' parameter is absent");
			}
			JToken jtoken2 = base.DirectConfig.SelectToken("config.__EVENTTARGET", false);
			if (jtoken2 == null)
			{
				throw new InvalidOperationException("Incorrect submit config - the '__EVENTTARGET' parameter is absent");
			}
			string a2 = JSON.ToString(jtoken2);
			if (a2 == this.UniqueID)
			{
				this.RaisePostBackEvent(JSON.ToString(jtoken));
			}
		}

		// Token: 0x06000A51 RID: 2641 RVA: 0x0001A0F4 File Offset: 0x000182F4
		internal void FireAsyncEvent(string eventName, ParameterCollection extraParams)
		{
			ComponentDirectEvents componentDirectEvents = this.DirectEvents;
			PropertyInfo property = componentDirectEvents.GetType().GetProperty(eventName);
			if (property.PropertyType != typeof(ComponentDirectEvent))
			{
				throw new HttpException("The ResourceManager has no listener with name '{0}'".FormatWith(eventName));
			}
			ComponentDirectEvent componentDirectEvent = property.GetValue(componentDirectEvents, null) as ComponentDirectEvent;
			if (componentDirectEvent == null || componentDirectEvent.IsDefault)
			{
				throw new HttpException("The ResourceManager has no listener with name '{0}' or handler is absent".FormatWith(eventName));
			}
			DirectEventArgs e = new DirectEventArgs(extraParams);
			componentDirectEvent.OnEvent(e);
		}

		// Token: 0x06000A52 RID: 2642 RVA: 0x0001A175 File Offset: 0x00018375
		private static bool HasChildNodes(XmlNode node)
		{
			return node.HasChildNodes && (node.ChildNodes.Count != 1 || node.FirstChild.NodeType != XmlNodeType.Text);
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="token"></param>
		/// <returns></returns>
		// Token: 0x06000A53 RID: 2643 RVA: 0x0001A1A0 File Offset: 0x000183A0
		[Description("")]
		public static ParameterCollection JTokenToParams(JToken token)
		{
			ParameterCollection parameterCollection = new ParameterCollection();
			if (token != null)
			{
				foreach (JToken jtoken in token.Children())
				{
					Parameter parameter = new Parameter();
					JProperty jproperty = jtoken as JProperty;
					if (jproperty != null)
					{
						parameter.Name = HttpUtility.HtmlDecode(jproperty.Name);
						if (jproperty.Value.Type != JTokenType.Null)
						{
							string text = (jproperty.Value.Type == JTokenType.String) ? ((string)jproperty.Value) : jproperty.Value.ToString(Newtonsoft.Json.Formatting.None, new JsonConverter[0]);
							if (text != null && jproperty.Value.Type != JTokenType.String)
							{
								text = text.Trim(new char[]
								{
									'"'
								});
							}
							parameter.Value = HttpUtility.HtmlDecode(text);
						}
						else
						{
							parameter.Value = null;
						}
					}
					JObject jobject = jtoken as JObject;
					if (jobject != null)
					{
						parameter.Params.AddRange(ResourceManager.JTokenToParams(jobject));
					}
					parameterCollection.Add(parameter);
				}
			}
			return parameterCollection;
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="eventArgument"></param>
		// Token: 0x06000A54 RID: 2644 RVA: 0x0001A2D0 File Offset: 0x000184D0
		[Description("")]
		public void RaisePostBackEvent(string eventArgument)
		{
			this.postbackPerformed = true;
			if (eventArgument.IsEmpty())
			{
				return;
			}
			string[] array = eventArgument.Split(new string[]
			{
				"|"
			}, StringSplitOptions.RemoveEmptyEntries);
			if (array.Length != 3)
			{
				return;
			}
			string value = array[1].Equals("postback") ? "PostBack" : array[1].ToCamelCase();
			AjaxRequestType ajaxRequestType = (AjaxRequestType)Enum.Parse(typeof(AjaxRequestType), value, true);
			string text = array[0];
			string text2 = array[2];
			if (!Enum.IsDefined(typeof(AjaxRequestType), ajaxRequestType))
			{
				throw new HttpException("Incorrect ajax request type - {0}".FormatWith(ajaxRequestType));
			}
			Control control = null;
			bool flag = ajaxRequestType == AjaxRequestType.Custom;
			bool flag2 = ajaxRequestType == AjaxRequestType.Public;
			if (!flag)
			{
				if (text == "-")
				{
					if (flag2)
					{
						control = this.Page;
					}
					else
					{
						control = this;
					}
				}
				else
				{
					control = ResourceManager.FindControlByConfigID(this.Page, text, true, null);
					if (control == null)
					{
						throw new HttpException("The control with ID '{0}' not found".FormatWith(text));
					}
				}
			}
			bool returnViewState = false;
			bool flag3 = false;
			ParameterCollection parameterCollection = new ParameterCollection();
			if (base.DirectConfig != null)
			{
				JToken jtoken = base.DirectConfig.SelectToken("config.viewStateMode", false);
				if (jtoken != null)
				{
					ViewStateMode viewStateMode = (ViewStateMode)Enum.Parse(typeof(ViewStateMode), JSON.ToString(jtoken), true);
					returnViewState = (viewStateMode == Ext.Net.ViewStateMode.Enabled);
				}
				JToken jtoken2 = base.DirectConfig.SelectToken("config.rethrowException");
				if (jtoken2 != null)
				{
					flag3 = bool.Parse(JSON.ToString(jtoken2));
				}
				JToken jtoken3 = base.DirectConfig.SelectToken("config.extraParams");
				if (jtoken3 != null)
				{
					parameterCollection = ResourceManager.JTokenToParams(jtoken3);
				}
			}
			ResourceManager.ReturnViewState = returnViewState;
			switch (ajaxRequestType)
			{
			case AjaxRequestType.Event:
			{
				Observable observable = control as Observable;
				if (observable == null)
				{
					if (!(control is ResourceManager))
					{
						throw new HttpException("The control with ID '{0}' is not Observable".FormatWith(text));
					}
					this.FireAsyncEvent(text2, parameterCollection);
				}
				if (observable != null)
				{
					observable.FireAsyncEvent(text2, parameterCollection);
					return;
				}
				return;
			}
			case AjaxRequestType.Bus:
			{
				Observable observable = control as Observable;
				if (observable == null)
				{
					throw new HttpException("The control with ID '{0}' is not Observable".FormatWith(text));
				}
				if (observable != null)
				{
					observable.FireBusEvent(text2, parameterCollection);
					return;
				}
				return;
			}
			case AjaxRequestType.Custom:
				using (IEnumerator<DirectEvent> enumerator = this.CustomDirectEvents.GetEnumerator())
				{
					while (enumerator.MoveNext())
					{
						DirectEvent directEvent = enumerator.Current;
						if (directEvent.EventID == text2)
						{
							directEvent.OnEvent(new DirectEventArgs(parameterCollection));
							break;
						}
					}
					return;
				}
				break;
			case AjaxRequestType.PostBack:
				break;
			case AjaxRequestType.Static:
				goto IL_3ED;
			case AjaxRequestType.Public:
			{
				if (control == null)
				{
					throw new HttpException("The control '{0}' of ajax instanse method not found".FormatWith(text));
				}
				HttpContext httpContext = HttpContext.Current;
				HandlerMethods handlerMethodsByType = HandlerMethods.GetHandlerMethodsByType(httpContext, control.GetType(), control.TemplateSourceDirectory, false);
				string text3 = text2;
				if (handlerMethodsByType == null)
				{
					throw new Exception("The handler '{0}' is absent!".FormatWith(httpContext.Request.FilePath));
				}
				if (text3.IsEmpty())
				{
					throw new Exception("The direct method is not defined!");
				}
				DirectMethod instanceMethod = handlerMethodsByType.GetInstanceMethod(text3);
				if (instanceMethod == null)
				{
					throw new Exception("The direct instance method '{0}' is absent!".FormatWith(text3));
				}
				try
				{
					object directMethodResult = instanceMethod.Invoke(control, parameterCollection);
					ResourceManager.DirectMethodResult = directMethodResult;
					return;
				}
				catch (TargetException)
				{
					this.ReInvokeDirectMethod(control, parameterCollection, httpContext, text3);
					return;
				}
				catch (TargetInvocationException ex)
				{
					ResourceManager.AjaxSuccess = false;
					ResourceManager.AjaxErrorMessage = (this.IsDebugging ? ex.InnerException.ToString() : ex.InnerException.Message);
					if (this.RethrowAjaxExceptions || flag3)
					{
						throw;
					}
					return;
				}
				catch (Exception ex2)
				{
					ResourceManager.AjaxSuccess = false;
					ResourceManager.AjaxErrorMessage = (this.IsDebugging ? ex2.ToString() : ex2.Message);
					if (this.RethrowAjaxExceptions || flag3)
					{
						throw;
					}
					return;
				}
				goto IL_3ED;
			}
			default:
				goto IL_3ED;
			}
			IAjaxPostBackEventHandler ajaxPostBackEventHandler = control as IAjaxPostBackEventHandler;
			if (ajaxPostBackEventHandler != null)
			{
				ajaxPostBackEventHandler.RaiseAjaxPostBackEvent(text2, parameterCollection);
				return;
			}
			IPostBackEventHandler postBackEventHandler = control as IPostBackEventHandler;
			if (postBackEventHandler == null)
			{
				throw new HttpException("The control with ID '{0}' is not IPostBackEventHandler".FormatWith(text));
			}
			postBackEventHandler.RaisePostBackEvent(text2);
			return;
			IL_3ED:
			throw new ArgumentOutOfRangeException(ajaxRequestType.ToString());
		}

		// Token: 0x06000A55 RID: 2645 RVA: 0x0001A714 File Offset: 0x00018914
		private void ReInvokeDirectMethod(Control ctrl, ParameterCollection extraParams, HttpContext context, string methodName)
		{
			try
			{
				HandlerMethods handlerMethodsByType = HandlerMethods.GetHandlerMethodsByType(context, ctrl.GetType(), ctrl.TemplateSourceDirectory, true);
				DirectMethod instanceMethod = handlerMethodsByType.GetInstanceMethod(methodName);
				object directMethodResult = instanceMethod.Invoke(ctrl, extraParams);
				ResourceManager.DirectMethodResult = directMethodResult;
			}
			catch (Exception ex)
			{
				ResourceManager.AjaxSuccess = false;
				ResourceManager.AjaxErrorMessage = (this.IsDebugging ? ex.ToString() : ex.Message);
				if (this.RethrowAjaxExceptions)
				{
					throw;
				}
			}
		}

		/// <summary>
		/// </summary>
		// Token: 0x1700021E RID: 542
		// (get) Token: 0x06000A56 RID: 2646 RVA: 0x0001A790 File Offset: 0x00018990
		// (set) Token: 0x06000A57 RID: 2647 RVA: 0x0001A7BD File Offset: 0x000189BD
		public static bool ReturnViewState
		{
			get
			{
				object obj = HttpContext.Current.Items["ExtNetParam_ReturnViewState"];
				return obj != null && (bool)obj;
			}
			set
			{
				HttpContext.Current.Items["ExtNetParam_ReturnViewState"] = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x1700021F RID: 543
		// (get) Token: 0x06000A58 RID: 2648 RVA: 0x0001A7D9 File Offset: 0x000189D9
		// (set) Token: 0x06000A59 RID: 2649 RVA: 0x0001A7EF File Offset: 0x000189EF
		[Description("")]
		public static object ServiceResponse
		{
			get
			{
				return HttpContext.Current.Items["ExtNetParam_ServiceResponse"];
			}
			set
			{
				HttpContext.Current.Items["ExtNetParam_ServiceResponse"] = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000220 RID: 544
		// (get) Token: 0x06000A5A RID: 2650 RVA: 0x0001A808 File Offset: 0x00018A08
		[Description("")]
		public static ParameterCollection ExtraParamsResponse
		{
			get
			{
				object obj = HttpContext.Current.Items["ExtNetParam_UserParamsResponse"];
				if (obj == null)
				{
					obj = new ParameterCollection();
					HttpContext.Current.Items["ExtNetParam_UserParamsResponse"] = obj;
				}
				return obj as ParameterCollection;
			}
		}

		/// <summary>
		/// </summary>
		// Token: 0x17000221 RID: 545
		// (get) Token: 0x06000A5B RID: 2651 RVA: 0x0001A84E File Offset: 0x00018A4E
		// (set) Token: 0x06000A5C RID: 2652 RVA: 0x0001A864 File Offset: 0x00018A64
		public static object DirectMethodResult
		{
			get
			{
				return HttpContext.Current.Items["ExtNetParam_DirectMethodResult"];
			}
			set
			{
				HttpContext.Current.Items["ExtNetParam_DirectMethodResult"] = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000222 RID: 546
		// (get) Token: 0x06000A5D RID: 2653 RVA: 0x0001A87C File Offset: 0x00018A7C
		// (set) Token: 0x06000A5E RID: 2654 RVA: 0x0001A8A9 File Offset: 0x00018AA9
		[Description("")]
		public static bool AjaxSuccess
		{
			get
			{
				object obj = HttpContext.Current.Items["AjaxSuccess"];
				return obj == null || (bool)obj;
			}
			set
			{
				HttpContext.Current.Items["AjaxSuccess"] = value;
			}
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x17000223 RID: 547
		// (get) Token: 0x06000A5F RID: 2655 RVA: 0x0001A8C8 File Offset: 0x00018AC8
		// (set) Token: 0x06000A60 RID: 2656 RVA: 0x0001A8F0 File Offset: 0x00018AF0
		[Description("")]
		public static string AjaxErrorMessage
		{
			get
			{
				object obj = HttpContext.Current.Items["AjaxErrorMessage"];
				return obj as string;
			}
			set
			{
				HttpContext.Current.Items["AjaxErrorMessage"] = value;
			}
		}

		// Token: 0x17000224 RID: 548
		// (get) Token: 0x06000A61 RID: 2657 RVA: 0x0001A908 File Offset: 0x00018B08
		internal new static List<ResourceItem> GlobalResources
		{
			get
			{
				if (HttpContext.Current == null)
				{
					return new List<ResourceItem>();
				}
				if (HttpContext.Current.Items["Ext.Net.GlobalResources"] == null)
				{
					List<ResourceItem> value = new List<ResourceItem>();
					HttpContext.Current.Items["Ext.Net.GlobalResources"] = value;
				}
				return (List<ResourceItem>)HttpContext.Current.Items["Ext.Net.GlobalResources"];
			}
		}

		// Token: 0x06000A62 RID: 2658 RVA: 0x0001A96C File Offset: 0x00018B6C
		internal static bool IsGlobalResourceRegistered(ResourceItem item)
		{
			foreach (ResourceItem resourceItem in ResourceManager.GlobalResources)
			{
				if (resourceItem.PathEmbedded == item.PathEmbedded)
				{
					return true;
				}
			}
			return false;
		}

		/// <summary>
		///
		/// </summary>
		/// <typeparam name="T"></typeparam>
		// Token: 0x06000A63 RID: 2659 RVA: 0x0001A9D4 File Offset: 0x00018BD4
		[Description("")]
		public static void RegisterControlResources<T>() where T : BaseControl, new()
		{
			T t = Activator.CreateInstance<T>();
			t.RegisterAllResources = true;
			t.RegisterScripts();
			t.RegisterStyles();
		}

		/// <summary>
		///
		/// </summary>
		// Token: 0x06000A64 RID: 2660 RVA: 0x0001AA0C File Offset: 0x00018C0C
		public static void RegisterControlResources(BaseControl baseControl)
		{
			List<BaseControl> list = ControlUtils.FindChildControls<BaseControl>(baseControl);
			list.Insert(0, baseControl);
			ResourceManager instance = ResourceManager.GetInstance();
			List<ResourceItem> globalResources = ResourceManager.GlobalResources;
			foreach (BaseControl baseControl2 in list)
			{
				foreach (ClientScriptItem item in baseControl2.GetScripts())
				{
					if (!ResourceManager.IsGlobalResourceRegistered(item))
					{
						globalResources.Add(item);
					}
				}
				foreach (ClientStyleItem item2 in baseControl2.GetStyles())
				{
					if (!ResourceManager.IsGlobalResourceRegistered(item2))
					{
						globalResources.Add(item2);
					}
				}
			}
		}

		/// <summary>
		///
		/// </summary>
		/// <returns></returns>
		// Token: 0x06000A65 RID: 2661 RVA: 0x0001AB14 File Offset: 0x00018D14
		public static bool IsMono()
		{
			if (ResourceManager.isMono == null)
			{
				ResourceManager.isMono = new bool?(Type.GetType("Mono.Runtime") != null);
			}
			return ResourceManager.isMono.Value;
		}

		/// <summary>
		///
		/// </summary>
		/// <returns></returns>
		// Token: 0x06000A66 RID: 2662 RVA: 0x0001AB46 File Offset: 0x00018D46
		public static bool IsMicrosoftCLR()
		{
			if (ResourceManager.isMicrosoftCLR == null)
			{
				ResourceManager.isMicrosoftCLR = new bool?(RuntimeEnvironment.GetRuntimeDirectory().Contains("Microsoft"));
			}
			return ResourceManager.isMicrosoftCLR.Value;
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="seed"></param>
		/// <param name="configID"></param>
		/// <param name="traverse"></param>
		/// <param name="branch"></param>
		/// <returns></returns>
		// Token: 0x06000A67 RID: 2663 RVA: 0x0001AB78 File Offset: 0x00018D78
		public static Control FindControlByConfigID(Control seed, string configID, bool traverse, Control branch)
		{
			if (seed == null || string.IsNullOrEmpty(configID))
			{
				return null;
			}
			Control control = (seed is INamingContainer) ? seed : seed.NamingContainer;
			if (control is BaseControl && configID.Equals(((BaseControl)control).ConfigID ?? ""))
			{
				return control;
			}
			Control control2 = null;
			string text = ((branch != null && branch is BaseControl) ? ((BaseControl)branch).ConfigID : ((branch != null) ? branch.ClientID : "")) ?? "";
			List<Control> list = new List<Control>();
			foreach (object obj in control.Controls)
			{
				Control control3 = (Control)obj;
				string value = control3.ID ?? "";
				string text2 = ((control3 is BaseControl) ? ((BaseControl)control3).ConfigID : control3.ClientID) ?? "";
				if ((text2.IsEmpty() && configID.Equals(value)) || configID.Equals(text2))
				{
					control2 = control3;
				}
				else if (ControlUtils.HasControls(control3) && (text.IsEmpty() || !text.Equals(text2)))
				{
					control2 = ResourceManager.FindChildControlByConfigID(control3, configID);
				}
				if (control2 != null)
				{
					break;
				}
			}
			if (traverse && control2 == null)
			{
				control2 = ResourceManager.FindControlByConfigID(control.NamingContainer, configID, true, control);
			}
			return control2;
		}

		/// <summary>
		///
		/// </summary>
		/// <param name="seed"></param>
		/// <param name="configID"></param>
		/// <returns></returns>
		// Token: 0x06000A68 RID: 2664 RVA: 0x0001AD00 File Offset: 0x00018F00
		public static Control FindChildControlByConfigID(Control seed, string configID)
		{
			if (seed == null || string.IsNullOrEmpty(configID))
			{
				return null;
			}
			Control control = null;
			foreach (object obj in seed.Controls)
			{
				Control control2 = (Control)obj;
				string value = control2.ID ?? "";
				string text = (control2 is BaseControl) ? ((BaseControl)control2).ConfigID : control2.ClientID;
				if ((text.IsEmpty() && configID.Equals(value)) || configID.Equals(text))
				{
					control = control2;
				}
				else if (ControlUtils.HasControls(control2))
				{
					control = ResourceManager.FindChildControlByConfigID(control2, configID);
				}
				if (control != null)
				{
					break;
				}
			}
			return control;
		}

		// Token: 0x040000D0 RID: 208
		private static string onReadyBegin = Net.CreateToken(typeof(AnchorTag), new Dictionary<string, string>
		{
			{
				"id",
				"ExtNetOnReadyBegin"
			}
		});

		// Token: 0x040000D1 RID: 209
		private static string onReadyEnd = Net.CreateToken(typeof(AnchorTag), new Dictionary<string, string>
		{
			{
				"id",
				"ExtNetOnReadyEnd"
			}
		});

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000D2 RID: 210
		[Description("")]
		public static readonly string OnReadyTemplate = string.Concat(new string[]
		{
			"Ext.onReady(function(){{",
			ResourceManager.onReadyBegin,
			"{0}",
			ResourceManager.onReadyEnd,
			"}});"
		});

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000D3 RID: 211
		[Description("")]
		public const string ScriptBlockTemplate = "    <script type=\"text/javascript\">\n    //<![CDATA[\n        {0}\n    //]]>\n    </script>\n";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000D4 RID: 212
		[Description("")]
		public const string SimpleScriptBlockTemplate = "\n    <script type=\"text/javascript\">{0}</script>";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000D5 RID: 213
		[Description("")]
		public const string ScriptIncludeTemplate = "\n    <script type=\"text/javascript\" src=\"{0}\"></script>";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000D6 RID: 214
		[Description("")]
		public const string StyleBlockTemplate = "\n    <style type=\"text/css\">\n{0}\n    </style>";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000D7 RID: 215
		[Description("")]
		public const string StyleBlockItemTemplate = "\n        {0}";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000D8 RID: 216
		[Description("")]
		public const string StyleIncludeTemplate = "\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" />";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000D9 RID: 217
		[Description("")]
		public const string ExtNetStyleIncludeTemplate = "\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" id=\"extnet-styles\" />";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000DA RID: 218
		[Description("")]
		public const string ResetStyleIncludeTemplate = "\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" id=\"extnet-resetstyles\" />";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000DB RID: 219
		[Description("")]
		public const string ThemeIncludeTemplate = "\n    <link type=\"text/css\" rel=\"stylesheet\" href=\"{0}\" id=\"ext-theme\" />";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000DC RID: 220
		[Description("")]
		public const string CommentTemplate = "\n    <!-- {0} -->";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000DD RID: 221
		[Description("")]
		public const string FunctionTemplate = "function(){{{0}}}";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000DE RID: 222
		[Description("")]
		public const string FunctionTemplateWithParams = "function({0}){{{1}}}";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000DF RID: 223
		[Description("")]
		public const string FilterMarker = "ExtNetInitScriptFilter";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000E0 RID: 224
		public const string INSTANCESCRIPT = "Ext.Net.ResourceMgr.InstanceScript";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000E1 RID: 225
		public const string BEFOREINITSCRIPT = "Ext.Net.ResourceMgr.BeforeInitScript";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000E2 RID: 226
		public const string GLOBAL_RESOURCES = "Ext.Net.GlobalResources";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000E3 RID: 227
		public const string GLOBAL_CLIENT_RESOURCES = "Ext.Net.GlobalClientResources";

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000E4 RID: 228
		public static readonly string WarningTemplate = "<Ext.Net.InitScript.Warning><script type=\"text/javascript\">Ext.onReady(function(){Ext.Msg.show({title:'Warning',msg:'The <code>web.config</code> file for this project is missing the required DirectRequestModule.<br /><br /><div style=\"margin-left:48px;\"><b>Example</b><br /><br /><code>&lt;system.web><br />&nbsp;&nbsp;&lt;httpModules><br />&nbsp;&nbsp;&nbsp;&nbsp;&lt;add name=\"DirectRequestModule\" type=\"Ext.Net.DirectRequestModule, Ext.Net\" /><br />&nbsp;&nbsp;&lt;/httpModules><br />&lt;/system.web></code><br /><br />More information available at \"<a href=\"https://examples.ext.net/?/Getting_Started/Introduction/Overview/\">Getting Started</a>\".</div><br />',buttons: Ext.Msg.OK,icon: Ext.MessageBox.WARNING});});</script></Ext.Net.InitScript.Warning>" + Net.CreateToken(typeof(ItemTag), new Dictionary<string, string>
		{
			{
				"selector",
				"warning"
			}
		}, "");

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000E5 RID: 229
		public static readonly string ViewStateToken = Net.CreateToken(typeof(ItemTag), new Dictionary<string, string>
		{
			{
				"selector",
				"viewstate"
			}
		}, "");

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000E6 RID: 230
		public static readonly string PostBackMethodToken = Net.CreateToken(typeof(ItemTag), new Dictionary<string, string>
		{
			{
				"selector",
				"postback"
			}
		}, "");

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000E7 RID: 231
		public static readonly string RemoveBlocksToken = Net.CreateToken(typeof(ItemTag), new Dictionary<string, string>
		{
			{
				"selector",
				"removeblocks"
			}
		}, "");

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000E8 RID: 232
		public static readonly string RemoveLeadingEmptyLines = Net.CreateToken(typeof(ItemTag), new Dictionary<string, string>
		{
			{
				"selector",
				"removeLeadingEmptyLines"
			}
		}, "");

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000E9 RID: 233
		public static readonly string RemoveLeadingEmptyLinesAfterForm = Net.CreateToken(typeof(ItemTag), new Dictionary<string, string>
		{
			{
				"selector",
				"removeLeadingEmptyLinesAfterForm"
			}
		}, "");

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000EA RID: 234
		public static readonly string InputsToken = Net.CreateToken(typeof(InputFieldsTag), new Dictionary<string, string>
		{
			{
				"ref",
				"init_script"
			},
			{
				"index",
				"-100"
			}
		}, "");

		/// <summary>
		///
		/// </summary>
		// Token: 0x040000EB RID: 235
		public static readonly string InputsVSToken = Net.CreateToken(typeof(InputFieldsTag), new Dictionary<string, string>
		{
			{
				"viewstate",
				"true"
			},
			{
				"ref",
				"init_script"
			},
			{
				"index",
				"-100"
			}
		}, "");

		// Token: 0x040000EC RID: 236
		private static Dictionary<string, FactoryResource> factory = new Dictionary<string, FactoryResource>();

		// Token: 0x040000ED RID: 237
		private static Dictionary<string, FactoryResource> factoryByInstance = new Dictionary<string, FactoryResource>();

		// Token: 0x040000EE RID: 238
		private ResourcesStrategy resourcesStrategy;

		// Token: 0x040000EF RID: 239
		private ResourcesStrategy defaultResourcesStrategy;

		// Token: 0x040000F0 RID: 240
		private static string CDNPlusVer = null;

		// Token: 0x040000F1 RID: 241
		private static Func<long, int> Oo10;

		// Token: 0x040000F2 RID: 242
		private static int oI1O = int.MaxValue;

		// Token: 0x040000F3 RID: 243
		private static long o1II;

		// Token: 0x040000F4 RID: 244
		private static readonly object loO1 = new object();

		// Token: 0x040000F5 RID: 245
		private static long oII0;

		// Token: 0x040000F6 RID: 246
		private List<Control> allUpdatePanels;

		// Token: 0x040000F7 RID: 247
		private List<Control> updatePanelsToRefresh;

		// Token: 0x040000F8 RID: 248
		private List<string> updatePanelIDsToRefresh;

		// Token: 0x040000F9 RID: 249
		private Control triggerUpdatePanel;

		// Token: 0x040000FA RID: 250
		private string triggerUpdatePanelID = "";

		// Token: 0x040000FB RID: 251
		private int ajaxTimeout = 30000;

		// Token: 0x040000FC RID: 252
		private DurationMessageCollection directEventDurationMessages;

		// Token: 0x040000FD RID: 253
		private bool? directEventForbidDurationMessages;

		// Token: 0x040000FE RID: 254
		private bool? directEventShowDurationMessages;

		// Token: 0x040000FF RID: 255
		private string directEventUrl;

		// Token: 0x04000100 RID: 256
		private object ajaxViewStateMode;

		// Token: 0x04000101 RID: 257
		private object directMethodProxy;

		// Token: 0x04000102 RID: 258
		private bool? enableKeyboardMode;

		// Token: 0x04000103 RID: 259
		private object idMode;

		// Token: 0x04000104 RID: 260
		private bool? gzip;

		// Token: 0x04000105 RID: 261
		private bool? cleanResourceUrl;

		// Token: 0x04000106 RID: 262
		private object initScriptMode;

		// Token: 0x04000107 RID: 263
		private object renderScripts;

		// Token: 0x04000108 RID: 264
		private object renderStyles;

		// Token: 0x04000109 RID: 265
		private string resourcePath;

		// Token: 0x0400010A RID: 266
		private object scriptMode;

		// Token: 0x0400010B RID: 267
		private bool? sourceFormatting;

		// Token: 0x0400010C RID: 268
		private object theme;

		// Token: 0x0400010D RID: 269
		private object stateProvider;

		// Token: 0x0400010E RID: 270
		private bool? quickTips;

		// Token: 0x0400010F RID: 271
		private string locale;

		// Token: 0x04000110 RID: 272
		private string directMethodNamespace;

		// Token: 0x04000111 RID: 273
		private bool? disableViewState;

		// Token: 0x04000112 RID: 274
		private bool? rethrowAjaxExceptions;

		// Token: 0x04000113 RID: 275
		private bool? showWarningOnAjaxFailure;

		// Token: 0x04000114 RID: 276
		private object lazyMode;

		// Token: 0x04000115 RID: 277
		private bool? submitDisabled;

		// Token: 0x04000116 RID: 278
		private string _namespace;

		// Token: 0x04000117 RID: 279
		private string licenseKey;

		// Token: 0x04000118 RID: 280
		private bool? rtl;

		// Token: 0x04000119 RID: 281
		private string themePath;

		// Token: 0x0400011A RID: 282
		private bool? resetStyles;

		// Token: 0x0400011B RID: 283
		private bool? enableAria;

		// Token: 0x0400011C RID: 284
		private bool? enableAriaButtons;

		// Token: 0x0400011D RID: 285
		private bool? enableAriaPanels;

		// Token: 0x0400011E RID: 286
		private string glyphFontFamily;

		// Token: 0x0400011F RID: 287
		private Type resourcesStrategyType;

		// Token: 0x04000120 RID: 288
		private List<string> scriptBeforeClientInitBag = new List<string>();

		// Token: 0x04000121 RID: 289
		private InsertOrderedDictionary<string, string> scriptClientSpecialInitBag = new InsertOrderedDictionary<string, string>();

		// Token: 0x04000122 RID: 290
		private InsertOrderedDictionary<string, string> scriptClientInitBag = new InsertOrderedDictionary<string, string>();

		// Token: 0x04000123 RID: 291
		private List<string> scriptAfterClientInitBag = new List<string>();

		// Token: 0x04000124 RID: 292
		private static string scriptOrderkey = "Ext.Net.ScriptOrder";

		// Token: 0x04000125 RID: 293
		private readonly SortedList<long, string> scriptOnReadyBag = new SortedList<long, string>();

		// Token: 0x04000126 RID: 294
		private InsertOrderedDictionary<string, string> clientScriptBlock = new InsertOrderedDictionary<string, string>();

		// Token: 0x04000127 RID: 295
		private InsertOrderedDictionary<string, string> clientScriptIncludeBag = new InsertOrderedDictionary<string, string>();

		// Token: 0x04000128 RID: 296
		private InsertOrderedDictionary<string, string> clientScriptIncludeInternalBag = new InsertOrderedDictionary<string, string>();

		// Token: 0x04000129 RID: 297
		private InsertOrderedDictionary<string, string> clientStyleBlockBag = new InsertOrderedDictionary<string, string>();

		// Token: 0x0400012A RID: 298
		private InsertOrderedDictionary<string, string> clientStyleIncludeBag = new InsertOrderedDictionary<string, string>();

		// Token: 0x0400012B RID: 299
		private InsertOrderedDictionary<string, string> clientStyleIncludeInternalBag = new InsertOrderedDictionary<string, string>();

		// Token: 0x0400012C RID: 300
		private InsertOrderedDictionary<string, string> themeIncludeInternalBag = new InsertOrderedDictionary<string, string>();

		// Token: 0x0400012D RID: 301
		private static List<string> locales;

		// Token: 0x0400012E RID: 302
		private static List<CultureInfo> supportedCultures;

		// Token: 0x0400012F RID: 303
		private bool isValidationFixRegistered;

		// Token: 0x04000131 RID: 305
		private bool hideInDesign;

		// Token: 0x04000132 RID: 306
		private bool hasRendered;

		// Token: 0x04000133 RID: 307
		private CultureInfo currentLocale;

		// Token: 0x04000134 RID: 308
		private List<Control> directMethodControls = new List<Control>();

		// Token: 0x04000135 RID: 309
		private List<Control> dynamicDirectMethodControls = new List<Control>();

		// Token: 0x04000136 RID: 310
		private List<string> initList;

		// Token: 0x04000137 RID: 311
		private List<string> excludeFromLazyInit;

		// Token: 0x04000138 RID: 312
		private List<string> lazyList;

		// Token: 0x04000139 RID: 313
		private static Regex ClientInit_RE = new Regex("({)([\\w\\.]+)(_ClientInit})", RegexOptions.Compiled);

		// Token: 0x0400013A RID: 314
		private readonly StringBuilder styleBuilder = new StringBuilder(256);

		// Token: 0x0400013B RID: 315
		private readonly StringBuilder scriptBuilder = new StringBuilder(256);

		// Token: 0x0400013C RID: 316
		private readonly StringBuilder scriptFilesBuilder = new StringBuilder(256);

		// Token: 0x0400013D RID: 317
		private List<ResourcePlaceHolder> resourceContainers;

		// Token: 0x0400013E RID: 318
		private bool validated;

		// Token: 0x0400013F RID: 319
		private ResourcePlaceHolder resourcePlaceHolder;

		// Token: 0x04000140 RID: 320
		private bool resourcePlaceHolderChecked;

		// Token: 0x04000141 RID: 321
		private ResourcePlaceHolder scriptFilesContainer;

		// Token: 0x04000142 RID: 322
		private bool scriptFilesContainerChecked;

		// Token: 0x04000143 RID: 323
		private ResourcePlaceHolder styleContainer;

		// Token: 0x04000144 RID: 324
		private bool styleContainerChecked;

		// Token: 0x04000145 RID: 325
		private Control microsoftScriptManager;

		/// <summary>
		///
		/// </summary>
		// Token: 0x04000146 RID: 326
		[Description("")]
		public const string ASSEMBLYSLUG = "Ext.Net.Build.Ext.Net";

		// Token: 0x04000147 RID: 327
		private static Regex CssWebResourceUrls_RE = new Regex("<%=WebResource\\([\"']?([^\\)]*?\\.(gif|png|css|ttf|eot|woff2|woff|svg|otf))[\"']?\\)%>", RegexOptions.Compiled);

		// Token: 0x04000148 RID: 328
		private List<Icon> registeredIcons = new List<Icon>();

		// Token: 0x04000149 RID: 329
		private List<string> registeredNS = new List<string>();

		// Token: 0x0400014A RID: 330
		private GlobalListeners globalEvents;

		// Token: 0x0400014B RID: 331
		private ResourceManagerListeners listeners;

		// Token: 0x0400014C RID: 332
		private ListenerCollection customListeners;

		// Token: 0x0400014D RID: 333
		private ResourceManagerDirectEvents directEvents;

		// Token: 0x0400014E RID: 334
		private DirectEventCollection customDirectEvents;

		// Token: 0x0400014F RID: 335
		private StartupMask startupMask;

		// Token: 0x04000150 RID: 336
		private AppInit app;

		// Token: 0x04000151 RID: 337
		internal bool postbackPerformed;

		// Token: 0x04000152 RID: 338
		private static bool? isMono = null;

		// Token: 0x04000153 RID: 339
		private static bool? isMicrosoftCLR = null;

		// Token: 0x02000557 RID: 1367
		private class I11I
		{
			// Token: 0x06005560 RID: 21856 RVA: 0x000D2D76 File Offset: 0x000D0F76
			public T o0OI<T>(object I01l, ResourceManager.I11I.IIlo OOoo, params object[] O1lO)
			{
				return this.O1I0<T>(I01l, OOoo, false, O1lO);
			}

			// Token: 0x06005561 RID: 21857 RVA: 0x000D2D82 File Offset: 0x000D0F82
			private I11I(Type I0lO, ResourceManager.I11I.IIlo lOI1)
			{
				this.o1OI = lOI1;
				this.OI1I = I0lO;
			}

			// Token: 0x06005562 RID: 21858 RVA: 0x000D2D98 File Offset: 0x000D0F98
			public object l0I0(ResourceManager.I11I.IIlo oO0o, params object[] I0oO)
			{
				Func<object[], object> func = ResourceManager.I11I.Io11(this.o000(), oO0o);
				object result;
				try
				{
					result = func(I0oO);
				}
				catch (TargetInvocationException ex)
				{
					throw ex.InnerException ?? ex;
				}
				return result;
			}

			// Token: 0x06005563 RID: 21859 RVA: 0x000D2DDC File Offset: 0x000D0FDC
			static I11I()
			{
				ResourceManager.I11I.I0OO = new ConcurrentDictionary<ResourceManager.I11I.IIlo, ResourceManager.I11I>();
				ResourceManager.I11I.I0OO.TryAdd(new ResourceManager.I11I.IIlo(null), new ResourceManager.I11I(typeof(ResourceManager.I11I), string.Empty));
				ResourceManager.I11I.OOI1 = new ConcurrentDictionary<ResourceManager.I11I.IIlo, Lazy<Type>>();
				ResourceManager.I11I.OOI1.TryAdd(new ResourceManager.I11I.IIlo(null), new Lazy<Type>(() => typeof(ResourceManager.I11I)));
				ResourceManager.I11I.OloI = new ConcurrentDictionary<ResourceManager.I11I.IIlo, Func<object[], object>>();
				ResourceManager.I11I.o1oo = new ConcurrentDictionary<ResourceManager.I11I.IIlo, Func<object, object[], object>>();
				ResourceManager.I11I.lo01 = new ConcurrentDictionary<ResourceManager.I11I.IIlo, PropertyInfo>();
				Type[] array = new Type[]
				{
					typeof(Assembly),
					typeof(Type)
				};
				Type[] array2 = array;
				for (int i = 0; i < array2.Length; i++)
				{
					Type t = array2[i];
					ResourceManager.I11I.OOI1.TryAdd(ResourceManager.I11I.lIOO(new object[]
					{
						t.FullName
					}), new Lazy<Type>(() => t));
				}
			}

			// Token: 0x06005564 RID: 21860 RVA: 0x000D2F3C File Offset: 0x000D113C
			private static Func<object[], object> Io11(Type IooO, ResourceManager.I11I.IIlo O1Ol)
			{
				Func<ConstructorInfo, bool> <>9__1;
				return ResourceManager.I11I.OloI.GetOrAdd(O1Ol, delegate(ResourceManager.I11I.IIlo ll00)
				{
					IEnumerable<ConstructorInfo> constructors = IooO.GetConstructors();
					Func<ConstructorInfo, bool> predicate;
					if ((predicate = <>9__1) == null)
					{
						predicate = (<>9__1 = ((ConstructorInfo o0o0) => O1Ol == ResourceManager.I11I.lIOO(new object[]
						{
							o0o0
						})));
					}
					ConstructorInfo @object = constructors.First(predicate);
					return new Func<object[], object>(@object.Invoke);
				});
			}

			// Token: 0x06005565 RID: 21861 RVA: 0x000D2F7C File Offset: 0x000D117C
			private T O1I0<T>(object OIO1, ResourceManager.I11I.IIlo oI0o, bool IO1l, params object[] IIlI)
			{
				Func<object, object[], object> func = ResourceManager.I11I.oIOl(this.o000(), oI0o);
				T result;
				try
				{
					Func<object, object[], object> func2 = func;
					object[] arg;
					if (!IO1l)
					{
						arg = IIlI;
					}
					else
					{
						(arg = new object[1])[0] = IIlI;
					}
					result = (T)((object)func2(OIO1, arg));
				}
				catch (TargetInvocationException ex)
				{
					throw ex.InnerException ?? ex;
				}
				return result;
			}

			// Token: 0x06005566 RID: 21862 RVA: 0x000D2FD8 File Offset: 0x000D11D8
			private void OlOo(object llI1, ResourceManager.I11I.IIlo Olol, bool IIIO, params object[] IOOO)
			{
				Func<object, object[], object> func = ResourceManager.I11I.oIOl(this.o000(), Olol);
				try
				{
					Func<object, object[], object> func2 = func;
					object[] arg;
					if (!IIIO)
					{
						arg = IOOO;
					}
					else
					{
						(arg = new object[1])[0] = IOOO;
					}
					func2(llI1, arg);
				}
				catch (TargetInvocationException ex)
				{
					throw ex.InnerException ?? ex;
				}
			}

			// Token: 0x06005567 RID: 21863 RVA: 0x000D302C File Offset: 0x000D122C
			public static ResourceManager.I11I lI10<TSibling>(ResourceManager.I11I.IIlo Oo0O)
			{
				return ResourceManager.I11I.I0OO.GetOrAdd(Oo0O, (ResourceManager.I11I.IIlo l1o1) => new ResourceManager.I11I(typeof(TSibling), Oo0O));
			}

			// Token: 0x06005568 RID: 21864 RVA: 0x000D3062 File Offset: 0x000D1262
			private Type o000()
			{
				return ResourceManager.I11I.OOI1.GetOrAdd(this.o1OI, (ResourceManager.I11I.IIlo Oo00) => new Lazy<Type>(delegate()
				{
					ResourceManager.I11I i11I = ResourceManager.I11I.lI10<Delegate>(ResourceManager.I11I.ol11);
					object oio = i11I[this.OI1I, ResourceManager.I11I.olO1];
					ResourceManager.I11I i11I2 = ResourceManager.I11I.lI10<Stream>(ResourceManager.I11I.ooII);
					object[] source = i11I2.O1I0<object[]>(oio, ResourceManager.I11I.oI01, false, new object[0]);
					ResourceManager.I11I o00o = ResourceManager.I11I.lI10<DateTime>(string.Empty);
					return source.First((object lI0o) => Oo00.Equals(o00o.O1I0<object>(null, ResourceManager.I11I.I01o, true, new object[]
					{
						lI0o
					}))) as Type;
				})).Value;
			}

			// Token: 0x06005569 RID: 21865 RVA: 0x000D3085 File Offset: 0x000D1285
			public void OIIl(object oIoO, ResourceManager.I11I.IIlo olII, params object[] I1OI)
			{
				this.OlOo(oIoO, olII, false, I1OI);
			}

			// Token: 0x170022E9 RID: 8937
			public object this[object I1O1, ResourceManager.I11I.IIlo O1II]
			{
				get
				{
					PropertyInfo propertyInfo = ResourceManager.I11I.o1Il(this.o000(), O1II);
					return propertyInfo.GetValue(I1O1, null);
				}
			}

			// Token: 0x0600556B RID: 21867 RVA: 0x000D30B8 File Offset: 0x000D12B8
			private static byte[] lOII(byte[] llIo, IEnumerable<object> lo0l)
			{
				return lo0l.Select(delegate(object Ioll)
				{
					string text = Ioll as string;
					if (text != null)
					{
						return Encoding.UTF8.GetBytes(text);
					}
					IEnumerable<byte> enumerable = Ioll as IEnumerable<byte>;
					if (enumerable != null)
					{
						return enumerable;
					}
					return Encoding.UTF8.GetBytes(string.Format("${0}", Ioll));
				}).SelectMany(delegate(IEnumerable<byte> looO, int Oool)
				{
					if (Oool != 0)
					{
						return llIo.Concat(looO);
					}
					return looO;
				}).ToArray<byte>();
			}

			// Token: 0x0600556C RID: 21868 RVA: 0x000D3110 File Offset: 0x000D1310
			private static Func<object, object[], object> oIOl(Type Ol1O, ResourceManager.I11I.IIlo O1oo)
			{
				Func<MethodInfo, bool> <>9__1;
				return ResourceManager.I11I.o1oo.GetOrAdd(O1oo, delegate(ResourceManager.I11I.IIlo lolo)
				{
					IEnumerable<MethodInfo> methods = Ol1O.GetMethods(BindingFlags.Instance | BindingFlags.Static | BindingFlags.Public | BindingFlags.NonPublic);
					Func<MethodInfo, bool> predicate;
					if ((predicate = <>9__1) == null)
					{
						predicate = (<>9__1 = ((MethodInfo IOll) => O1oo == ResourceManager.I11I.lIOO(new object[]
						{
							IOll
						})));
					}
					MethodInfo @object = methods.First(predicate);
					return new Func<object, object[], object>(@object.Invoke);
				});
			}

			// Token: 0x0600556D RID: 21869 RVA: 0x000D3150 File Offset: 0x000D1350
			private static ResourceManager.I11I.IIlo lIOO(params object[] lI0I)
			{
				if (lI0I != null && lI0I.Length == 1)
				{
					Type type = lI0I[0] as Type;
					ConstructorInfo constructorInfo = lI0I[0] as ConstructorInfo;
					MethodInfo methodInfo = lI0I[0] as MethodInfo;
					PropertyInfo propertyInfo = lI0I[0] as PropertyInfo;
					if (type != null)
					{
						return ResourceManager.I11I.lIOO(new object[]
						{
							type.FullName
						});
					}
					if (propertyInfo != null)
					{
						return ResourceManager.I11I.lIOO(new object[]
						{
							propertyInfo.Name
						});
					}
					if (methodInfo != null)
					{
						object[] array = new object[3];
						array[0] = methodInfo.Name;
						array[1] = methodInfo.ReturnType.Name;
						array[2] = (from lIO1 in methodInfo.GetParameters()
						select lIO1.ParameterType.Name).ToArray<string>();
						return ResourceManager.I11I.lIOO(array);
					}
					if (constructorInfo != null)
					{
						object[] array2 = new object[3];
						int num = 0;
						Type declaringType = constructorInfo.DeclaringType;
						array2[num] = ((declaringType != null) ? declaringType.Name : null);
						array2[1] = constructorInfo.Name;
						array2[2] = (from oIl0 in constructorInfo.GetParameters()
						select oIl0.ParameterType.Name).ToArray<string>();
						return ResourceManager.I11I.lIOO(array2);
					}
				}
				object[] I11o = new object[]
				{
					"["
				};
				object[] loIo = new object[]
				{
					"]"
				};
				byte[] o01l = Encoding.UTF8.GetBytes("_");
				byte[] buffer = ResourceManager.I11I.lOII(o01l, from object[] lllO in (from l00l in lI0I ?? new object[0]
				select l00l ?? new object[1]).Select(delegate(object lI1o)
				{
					if (!lI1o.GetType().IsArray)
					{
						return new object[]
						{
							lI1o
						};
					}
					return lI1o;
				})
				select ResourceManager.I11I.lOII(o01l, ((lllO.Length > 1) ? I11o : new object[0]).Concat(lllO).Concat((lllO.Length > 1) ? loIo : new object[0])) into lIo1
				select lIo1.Concat(Encoding.UTF8.GetBytes(lIo1.Length.ToString())));
				ResourceManager.I11I.IIlo result;
				using (HashAlgorithm hashAlgorithm = HashAlgorithm.Create(Encoding.UTF32.GetString(Convert.FromBase64String("UwAAAEgAAABBAAAAMQAAAA=="))))
				{
					if (hashAlgorithm == null)
					{
						throw new InvalidOperationException("Unexpected environment.");
					}
					byte[] olII = hashAlgorithm.ComputeHash(buffer);
					result = olII;
				}
				return result;
			}

			// Token: 0x0600556E RID: 21870 RVA: 0x000D33D0 File Offset: 0x000D15D0
			public Func<object, object[], object> ooIO(ResourceManager.I11I.IIlo loII)
			{
				return ResourceManager.I11I.oIOl(this.o000(), loII);
			}

			// Token: 0x0600556F RID: 21871 RVA: 0x000D33E0 File Offset: 0x000D15E0
			private static PropertyInfo o1Il(Type lIOo, ResourceManager.I11I.IIlo l11l)
			{
				return ResourceManager.I11I.lo01.GetOrAdd(l11l, delegate(ResourceManager.I11I.IIlo l0oI)
				{
					ResourceManager.I11I i11I = ResourceManager.I11I.lI10<bool>(ResourceManager.I11I.ol11);
					object[] source = i11I.O1I0<object[]>(lIOo, ResourceManager.I11I.oIll, false, new object[0]);
					ResourceManager.I11I O00l = ResourceManager.I11I.lI10<Assembly>(string.Empty);
					return (PropertyInfo)source.First((object O0o1) => l11l.Equals(O00l.O1I0<object>(null, ResourceManager.I11I.I01o, true, new object[]
					{
						O0o1
					})));
				});
			}

			// Token: 0x04001926 RID: 6438
			private static readonly ResourceManager.I11I.IIlo olO1 = "6102767c67e0647f6f586c540ff1f7efb7900fd1";

			// Token: 0x04001927 RID: 6439
			private static readonly ConcurrentDictionary<ResourceManager.I11I.IIlo, ResourceManager.I11I> I0OO;

			// Token: 0x04001928 RID: 6440
			private static readonly ConcurrentDictionary<ResourceManager.I11I.IIlo, PropertyInfo> lo01;

			// Token: 0x04001929 RID: 6441
			private static readonly ConcurrentDictionary<ResourceManager.I11I.IIlo, Func<object[], object>> OloI;

			// Token: 0x0400192A RID: 6442
			private static readonly ResourceManager.I11I.IIlo ol11 = "cf2456bad28acfcb4eff3269e5a088b08352f5cb";

			// Token: 0x0400192B RID: 6443
			private static readonly ResourceManager.I11I.IIlo oI01 = "078cdfcbb5b474bf8cdeaa6e3e7c0cf1d4036187";

			// Token: 0x0400192C RID: 6444
			private static readonly ConcurrentDictionary<ResourceManager.I11I.IIlo, Lazy<Type>> OOI1;

			// Token: 0x0400192D RID: 6445
			private readonly Type OI1I;

			// Token: 0x0400192E RID: 6446
			private static readonly ResourceManager.I11I.IIlo oIll = "4d439463a34888bc97193106d4714347e22ebec5";

			// Token: 0x0400192F RID: 6447
			private readonly ResourceManager.I11I.IIlo o1OI;

			// Token: 0x04001930 RID: 6448
			private static readonly ResourceManager.I11I.IIlo I01o = "cecf21397f4e60c2a394c7fc02f3da95b4a3ca7e";

			// Token: 0x04001931 RID: 6449
			private static readonly ResourceManager.I11I.IIlo ooII = "0f540117f8ff5d82876f62f014c31af9484dd8db";

			// Token: 0x04001932 RID: 6450
			private static readonly ConcurrentDictionary<ResourceManager.I11I.IIlo, Func<object, object[], object>> o1oo;

			// Token: 0x02000A8F RID: 2703
			public class IIlo
			{
				// Token: 0x06008A68 RID: 35432 RVA: 0x0010EC04 File Offset: 0x0010CE04
				public static bool operator !=(ResourceManager.I11I.IIlo OolI, ResourceManager.I11I.IIlo lool)
				{
					return !object.Equals(OolI, lool);
				}

				// Token: 0x06008A69 RID: 35433 RVA: 0x0010EC10 File Offset: 0x0010CE10
				public override bool Equals(object IoOI)
				{
					return IoOI != null && (this == IoOI || (!(IoOI.GetType() != base.GetType()) && this.O11I((ResourceManager.I11I.IIlo)IoOI)));
				}

				// Token: 0x06008A6A RID: 35434 RVA: 0x0010EC40 File Offset: 0x0010CE40
				public override int GetHashCode()
				{
					int num = 23;
					foreach (byte b in this.Data)
					{
						num ^= (int)b;
					}
					return num;
				}

				// Token: 0x06008A6B RID: 35435 RVA: 0x0010EC70 File Offset: 0x0010CE70
				private bool O11I(ResourceManager.I11I.IIlo I0OI)
				{
					return !(I0OI == null) && I0OI.Data.Length == this.Data.Length && !this.Data.Where((byte OO1l, int o0Io) => OO1l != I0OI.Data[o0Io]).Any<byte>();
				}

				// Token: 0x06008A6C RID: 35436 RVA: 0x0010ECD0 File Offset: 0x0010CED0
				public static implicit operator ResourceManager.I11I.IIlo(string loI0)
				{
					byte[] ilI = (from Il1O in loI0.Select(delegate(char oo00, int IIOI)
					{
						if (IIOI % 2 != 0)
						{
							return null;
						}
						return new string(new char[]
						{
							loI0[IIOI + 1],
							oo00
						});
					})
					where Il1O != null
					select Il1O into Ooo1
					select byte.Parse(Ooo1, NumberStyles.HexNumber)).ToArray<byte>();
					return new ResourceManager.I11I.IIlo(ilI);
				}

				// Token: 0x06008A6D RID: 35437 RVA: 0x0010ED55 File Offset: 0x0010CF55
				public static bool operator ==(ResourceManager.I11I.IIlo I110, ResourceManager.I11I.IIlo O100)
				{
					return object.Equals(I110, O100);
				}

				// Token: 0x17003062 RID: 12386
				// (get) Token: 0x06008A6E RID: 35438 RVA: 0x0010ED5E File Offset: 0x0010CF5E
				private byte[] Data { get; }

				// Token: 0x06008A6F RID: 35439 RVA: 0x0010ED66 File Offset: 0x0010CF66
				public IIlo(byte[] IlI1)
				{
					this.Data = (IlI1 ?? new byte[0]);
				}

				// Token: 0x06008A70 RID: 35440 RVA: 0x0010ED7F File Offset: 0x0010CF7F
				public static implicit operator ResourceManager.I11I.IIlo(byte[] OlII)
				{
					return new ResourceManager.I11I.IIlo(OlII);
				}
			}
		}

		/// <summary>
		/// Private class to avoid boxing/unboxing operation during placing to HttpContext.Current.Items
		/// </summary>
		// Token: 0x02000558 RID: 1368
		private class CounterStore
		{
			/// <summary>
			///
			/// </summary>
			// Token: 0x04001933 RID: 6451
			public int counter;
		}

		// Token: 0x02000559 RID: 1369
		private class DirectMethodList : List<DirectMethod>
		{
		}
	}
}
